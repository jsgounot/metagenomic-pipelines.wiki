### Bash commands

Random command lines I'm using a lot and always googling.

```bash
tar cfv - paths-to-archive | pigz -9 -p 32 > archive.tar.gz
```

Untar

```bash
tar -xvzf foo.tar.gz
```

Compress all directories:

```bash
for fname in *; do tar cfv - $fname | pigz -9 -p 32 > $fname.tar.gz; done
```

[Check tar.gz completeness](https://stackoverflow.com/questions/2001709/how-to-check-if-a-unix-tar-gz-file-is-a-valid-file-without-uncompressing). Result must be 0.

```bash
for fname in *.tar.gz; do gunzip -t $fname; echo $fname $?; done
```

Second check

```bash
for fname in *.tar.gz; do gunzip -c $fname | tar -t > /dev/null; echo $fname $?; done
```

List tar.gz content

```bash
tar -ztvf fname.tar.gz
```

[Find the biggest file in a directory](https://unix.stackexchange.com/questions/140367/finding-all-large-files-in-the-root-filesystem).

```bash
find dname -type f -size +100M -exec du -sh {} ';' | sort -rh | head -n50
```

### Python code

#### Graphic

Make SVG files much better

```python
import matplotlib as mpl
mpl.rcParams['svg.fonttype'] = 'none' # Output SVG with text as text, not curves
mpl.rcParams['savefig.transparent'] = True # Save w/ transparent background by default
```

#### Pandas

Read from tar files

```python
import tarfile
import fnmatch

def read_from_tar(fname, pattern, sfun=None, ** kwargs):
    df = []
    with tarfile.open(fname, "r:*") as tar:
        for fname in tar.getnames():
            # print (fname)
            if fnmatch.fnmatch(fname, pattern):
                sdf = pd.read_csv(tar.extractfile(fname), ** kwargs)
                if sfun is not None: sfun(sdf, fname)                        
                df.append(sdf)
    return pd.concat(df)
```

Same thing but for json files

```python

def read_json_from_tar(fname, pattern, sfun=None, ** kwargs):
    data = {}
    with tarfile.open(fname, "r:*") as tar:
        for fname in tar.getnames():
            #print (fname)
            if fnmatch.fnmatch(fname, pattern):
                jdata = json.load(tar.extractfile(fname))
                if sfun: fname = sfun(fname)
                data[fname] = jdata                 
    return data
```

Read from scp

```python
import pandas as pd
import paramiko

# Adapted from https://gist.github.com/Kautenja/1044ea96d08330b0bdb53d5bbab87959

class Client():
    def __init__(self, username, hostname, key_filename):
        self.client = paramiko.SSHClient()
        self.client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        self.client.connect(hostname, username=username, key_filename=key_filename)
        
    def __del__(self):
        self.client.close()
        
    def load_df_sftp(self, remotepath, * args, ** kwargs):
        sftp = self.client.open_sftp()
        remote_file = sftp.open(remotepath)
        dataframe = pd.read_csv(remote_file, *args, **kwargs)
        remote_file.close()
        sftp.close()
        return dataframe
```