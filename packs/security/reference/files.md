---
surface: security
tier: prompt
languages: all
---

- [contain-resolved-paths] Open a file named by untrusted input through a root-confined API, or resolve it canonically and confirm by path component that it stays under the base directory.
  prefer: resolved = realpath(join(base, name)); require commonpath([base, resolved]) == base
  avoid: open(join(base, name)) after stripping ".." from name
- [generate-stored-file-names] Name a stored file with a server-generated identifier and keep the client-supplied filename only as metadata.
  prefer: path = uploads / f"{uuid4()}.pdf"; record.original_name = upload.filename
  avoid: path = uploads / upload.filename
- [contain-archive-entries] Write only regular files and directories whose resolved destination stays under the extraction directory when extracting an archive the application did not create.
  prefer: reject the entry when it is a link or resolve(dest / entry.name) is outside dest
  avoid: write to join(dest, entry.name) for every entry
- [cap-decompressed-output] Count bytes while decompressing untrusted input and stop at a configured total size and entry count instead of trusting the sizes the archive declares.
  prefer: copy each entry through a reader capped at the remaining byte budget
  avoid: if entry.size < MAX then read the whole entry
- [open-instead-of-precheck] Open, create or delete the file directly and handle the resulting error instead of checking the path with an exists, access or stat call first.
  prefer: try open(path) and handle the not-found or permission error
  avoid: if os.path.exists(path) and os.access(path, os.R_OK): open(path)
- [create-temp-files-securely] Create temporary files and directories with the platform's secure temp API instead of composing a name under a shared temp directory.
  prefer: fd, path = tempfile.mkstemp(suffix=".csv")
  avoid: path = os.path.join(tempfile.gettempdir(), f"export-{os.getpid()}.csv")
- [create-exclusively] Open with the exclusive-create flag when creating a lock file, PID file, generated credential or other file that is not meant to replace or follow an existing one.
  prefer: open(path, "x")
  avoid: if not os.path.exists(path): open(path, "w")
- [set-file-mode-at-creation] Pass a restrictive mode in the call that creates a file holding secrets or private data instead of creating it with default permissions and changing them afterwards.
  prefer: fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
  avoid: open(path, "w").write(secret); os.chmod(path, 0o600)
- [replace-files-by-rename] Write a replacement to a temporary file in the same directory and rename it over the target instead of rewriting in place a file that other processes read.
  prefer: write the new content to a temp file beside the target, then os.replace(tmp, target)
  avoid: open(target, "w").write(new_content)
