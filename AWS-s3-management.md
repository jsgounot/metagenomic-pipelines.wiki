# Using AWS CLI (version 1)

Download awscli either on their website or using conda:

```bash
mamba install -c conda-forge awscli
```

You may need credential for a bucket and create a profile:

```bash
aws configure --profile <PROFILE_NAME>
```

Put your preferences, ex `ap-southeast-1` for region and `JSON` for format.

You can list current profiles this way:
```bash
cat ~/.aws/credentials
```

You can then use the profile for queries:
```bash
aws s3 ls s3://<S3_BUCKET_NAME>/<PATH> --profile <PROFILE_NAME>
aws s3 cp <LOCAL_FILE> s3://<S3_BUCKET_NAME>/<PATH> --recursive --profile <PROFILE_NAME>
aws s3 sync <LOCAL_FILE> s3://<S3_BUCKET_NAME>/<PATH> --profile <PROFILE_NAME>
```

# Compressing s3 directories

You can use the python code below to compress directories from an existing s3 bucket.

```python3
import subprocess, os   

def compress_rm(s3url, profile_name, threads):
    print (f'Compress and remove s3 directory: {s3url}')
    if not s3url.endswith('/'): s3url += '/'
    dname = s3url.split('/')
    assert dname[-1] == ''
    dname = dname[-2]

    if os.path.exists(dname):
        raise Exception(dname)

    print ('[1] Sync to local')
    cmdline = f'aws s3 sync {s3url} {dname} --profile {profile_name}'
    subprocess.run(cmdline, capture_output=False, text=True, shell=True)

    print ('[2] Produce tree')
    cmdline = f'tree -h {dname} > {dname}.tree.txt'
    subprocess.run(cmdline, capture_output=False, text=True, shell=True)

    print ('[3] Compress')
    cmdline = f'tar cf - {dname} --remove-files | pigz -9 -p {threads} > {dname}.tar.gz'
    subprocess.run(cmdline, capture_output=False, text=True, shell=True)

    print ('[4] Copy files to s3')
    outfile = s3url[:-1] + '.tar.gz'
    cmdline = f'aws s3 cp {dname}.tar.gz {outfile} --profile {profile_name}'
    subprocess.run(cmdline, capture_output=False, text=True, shell=True)

    outfile = s3url[:-1] + '.tree.txt'
    cmdline = f'aws s3 cp {dname}.tree.txt {outfile} --profile {profile_name}'
    subprocess.run(cmdline, capture_output=False, text=True, shell=True)
    
    print ('[5] Remove directory from s3 bucket')
    cmdline = f'aws s3 rm {s3url} --recursive --profile {profile_name}'
    subprocess.run(cmdline, capture_output=False, text=True, shell=True)

    print ('[6] Remove local files')
    os.remove(f'{dname}.tar.gz')
    os.remove(f'{dname}.tree.txt')

def glob_dir(s3url, profile_name, exclude=[]):
    print (f'Search directories in s3url: {s3url}')
    if not s3url.endswith('/'): s3url += '/'
    exclude = [item if item.endswith('/') else item + '/' for item in exclude]
    cmdline = f'aws s3 ls {s3url} --profile {profile_name}'
    result = subprocess.run(cmdline, capture_output=True, text=True, shell=True)
    output = result.stdout.strip().split('\n')

    res = []
    for line in output:
        line = line.strip().split()
        if line[0] == 'PRE' and line[1] not in exclude:
            res.append(s3url + line[1])

    print (f'Found {len(res)} directories')
    return (res)

def glob_compress(s3url, profile_name, threads, exclude=[]):
    dnames = glob_dir(s3url, profile_name, exclude=exclude)
    for idx, dname in enumerate(dnames, start=1):
        print (f'[{idx}/{len(dnames)}] Run compress for {s3url}')
        compress_rm(dname, profile_name, threads)

glob_compress(s3url, profile_name, threads, exclude=[])
```