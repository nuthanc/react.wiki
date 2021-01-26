```py
import os

dest_file = open('test.md', 'a')
for root, dirs, files in os.walk("../udemy_react/blog"):
    cur_dir = root.split(os.sep).pop()
    if cur_dir == 'public':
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