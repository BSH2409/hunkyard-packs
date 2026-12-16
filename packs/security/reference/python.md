---
surface: security
tier: edit
languages: python
---

- [python-subprocess-argument-list] Pass `subprocess.run` a list of arguments with `shell` left at its default instead of formatting values into a string for `shell=True`, `os.system` or `os.popen`.
  prefer: subprocess.run(["git", "clone", "--", repo_url, target_dir], check=True)
  avoid: subprocess.run(f"git clone {repo_url} {target_dir}", shell=True)
- [python-load-untrusted-data-as-json] Deserialize data from requests, queues, caches and uploads with `json` or a schema parser instead of `pickle`, `shelve`, `marshal`, `dill` or `jsonpickle`.
  prefer: job = JobPayload.model_validate_json(message_body)
  avoid: job = pickle.loads(message_body)
- [python-yaml-safe-load] Parse YAML with `yaml.safe_load` or `Loader=yaml.SafeLoader` instead of `yaml.load` with `Loader`, `FullLoader` or `UnsafeLoader`.
  prefer: config = yaml.safe_load(stream)
  avoid: config = yaml.load(stream, Loader=yaml.Loader)
- [python-restricted-model-loaders] Keep `weights_only=True` on `torch.load` and `allow_pickle=False` on `numpy.load` when loading files the application did not write.
  prefer: state = torch.load(checkpoint_path, weights_only=True)
  avoid: state = torch.load(checkpoint_path, weights_only=False)
- [python-contain-resolved-paths] Check an input-derived path with `resolve()` and `is_relative_to` on the resolved base before opening it instead of `os.path.join` alone, `str.startswith` or `os.path.commonprefix`.
  prefer: target = (base / name).resolve(); target.is_relative_to(base.resolve())
  avoid: os.path.join(base, name).startswith(base)
- [python-tar-data-filter] Pass `filter="data"` to `TarFile.extractall`, `TarFile.extract` and `shutil.unpack_archive` in projects that support a Python version below 3.14.
  prefer: archive.extractall(target_dir, filter="data")
  avoid: archive.extractall(target_dir)
- [python-secrets-tokens] Generate tokens, reset codes, API keys and salts with the `secrets` module instead of `random`, `uuid.uuid1` or a hash of the time.
  prefer: reset_token = secrets.token_urlsafe(32)
  avoid: reset_token = "".join(random.choices(string.ascii_letters, k=32))
- [python-compare-digest] Compare tokens, signatures and digests with `hmac.compare_digest` instead of `==`.
  prefer: hmac.compare_digest(expected_signature, given_signature)
  avoid: expected_signature == given_signature
- [python-jinja-autoescape] Construct `jinja2.Environment` with `autoescape=select_autoescape()` instead of relying on its default, which leaves autoescaping off.
  prefer: Environment(loader=loader, autoescape=select_autoescape())
  avoid: Environment(loader=loader)
