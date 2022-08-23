### Bash commands

Random command lines I'm using a lot and always googling.

```bash
tar cfv - paths-to-archive | pigz -9 -p 32 > archive.tar.gz
```

Untar

```bash
tar -xvzf foo.tar.gz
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