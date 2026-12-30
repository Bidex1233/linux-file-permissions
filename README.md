# File permissions in Linux

## Project description

The research team at my organization needed the file permissions in the projects directory updated, because some did not match the level of access each user should have. I used Linux commands to check the existing permissions, interpret them, and remove or grant access on a regular file, a hidden file and a directory. This helps keep the system secure by giving each user only the access they need.

## Check file and directory details

I used the following command in the projects directory:

```bash
ls -la
```

The ls command lists the contents of a directory. The -l option shows details, including permissions, owner and group. The -a option also shows hidden files, whose names begin with a period. The output showed one subdirectory (drafts), one hidden file (.project_x.txt) and four project files.

![check](images/check.png)

*Figure 1: Listing of the projects directory with permissions, including hidden files*

## Describe the permissions string

Each line of the output begins with a 10-character permissions string. For example, project_t.txt has the string -rw-rw-r--:

- Character 1 shows the file type: - is a regular file and d is a directory.

- Characters 2 to 4 (rw-) are the user's permissions: read and write.

- Characters 5 to 7 (rw-) are the group's permissions: read and write.

- Characters 8 to 10 (r--) are the permissions of others: read only.

Here r means read, w means write, x means execute and - means the permission is not granted. For a directory, execute means permission to enter it and access its contents.

## Change file permissions

The organization does not allow others to have write access to any file, and project_m.txt is restricted to the user only. I used these commands:

```bash
chmod o-w project_k.txt
```

```bash
chmod g-r project_m.txt
```

The chmod command changes permissions. u, g and o stand for user, group and others, + adds a permission and - removes it. The first command removed write access for others on project_k.txt. The second removed the group's read access to project_m.txt.

![file](images/file.png)

*Figure 2: Result: project_k.txt is -rw-rw-r-- and project_m.txt is -rw-------*

## Change file permissions on a hidden file

The hidden file .project_x.txt is archived, so no one should be able to write to it. The user and group should only be able to read it. I used this command:

```bash
chmod g-w,g+r,o-r .project_x.txt
```

It removed write access from the group, gave the group read access and removed read access from others. The permissions changed from -r---w-r-- to -r--r-----.

![hidden](images/hidden.png)

*Figure 3: The hidden file before the command (top) and after it (bottom)*

## Change directory permissions

Only the researcher2 user should be able to access the drafts directory and its contents. The group had execute permission, so I removed it:

```bash
chmod g-x drafts
```

The permissions changed from drwx--x--- to drwx------, so only researcher2 can now enter the directory.

![dir](images/dir.png)

*Figure 4: The drafts directory before and after removing group execute permission*

## Summary

I changed permissions to match the access my organization requires. I first used ls -la to review the files and directory, then used chmod to make each change:

- project_k.txt: removed write access for others.

- project_m.txt: removed read access for the group.

- .project_x.txt: user and group can read only; others have no access.

- drafts: only researcher2 has access.

These changes follow the principle of least privilege and reduce the risk of unauthorized access.
