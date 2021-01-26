```py
import os

projects = ['streams', 'translate', 'hooks-simple', 'seasons-hooks']
for project in projects:
    dest_file = open(f'{project}.md', 'a')
    for root, dirs, files in os.walk(f"../udemy_react/{project}"):
        cur_dir = root.split(os.sep).pop()
        if cur_dir == 'public' or 'node_modules' in root:
            continue
        if 'README.md' in files:
            src_file = open(os.path.join(root, 'README.md'))
            line = src_file.readline()
            while line:
                dest_file.write(line)
                line = src_file.readline()
            src_file.close()
        if 'src' in root:
            for file in files:
                if 'package' in file:
                    continue
                src_file = open(os.path.join(root, file))
                line = src_file.readline()
                suffix = file.split(".")[1]
                dest_file.write(f"\n```{suffix}\n")
                dest_file.write(f"// {cur_dir}'s {file}\n")
                while line:
                    dest_file.write(line)
                    line = src_file.readline()
                src_file.close()
                dest_file.write("\n```\n")

    dest_file.close()

```

### All in One

```py
import os

projects = ['streams', 'translate', 'hooks-simple', 'seasons-hooks']
dest_file = open('All-of-React-and-Redux-in-One-Page.md', 'a')
for project in projects:
    for root, dirs, files in os.walk(f"../udemy_react/{project}"):
        cur_dir = root.split(os.sep).pop()
        if cur_dir == 'public' or 'node_modules' in root:
            continue
        if 'README.md' in files:
            src_file = open(os.path.join(root, 'README.md'))
            line = src_file.readline()
            while line:
                dest_file.write(line)
                line = src_file.readline()
            src_file.close()
        if 'src' in root:
            for file in files:
                if 'package' in file:
                    continue
                src_file = open(os.path.join(root, file))
                line = src_file.readline()
                suffix = file.split(".")[1]
                dest_file.write(f"\n```{suffix}\n")
                dest_file.write(f"// {cur_dir}'s {file}\n")
                while line:
                    dest_file.write(line)
                    line = src_file.readline()
                src_file.close()
                dest_file.write("\n```\n")

dest_file.close()
```