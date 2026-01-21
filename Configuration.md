# Ramifier Configuration

This page explains how to configure **Ramifier** using the `config.yaml` file.

---

## 1. Configuration File Location

Ramifier looks for the configuration file at:

```
~/.config/ramifier/config.yaml
```

If it does not exist, create it manually.

---

## 2. Basic Structure

Example configuration:

```yaml
targets:
  - name: my_folder
    path: /path/to/folder
    backup_path: /backup/path          # optional, default: ~/.local/share/ramifier/<target_name>
    max_backups: 5                     # optional, default: 3
    interval:                          # optional, can be static, dynamic, or smart
      mode: static                     # "static", "dynamic", or "smart", default: static
      value: 45                        # used for static mode (minutes), default: 30
      min: 5                           # optional, minimum interval for dynamic/smart mode, default: 5
      max: 150                         # optional, maximum interval for dynamic/smart mode, default: 100
      history_len: 5                   # optional, number of hash history entries for dynamic/smart, default: 5
    compression_level: 1               # optional, default: 3 (Zstandard, 1–22)
    compression_threads: 0             # optional, default: 0 (auto)

```

---

## 3. Target Fields Explained

- **name**: Unique identifier for the target directory.
- **path**: Absolute path to the directory you want to move to RAM.
- **backup_path**: Optional path where backups will be stored (default: ~/.local/share/ramifier/<target_name>).
- **max_backups**: Maximum number of backup files to keep. Older backups are deleted automatically.
- **interval**: Backup interval configuration.
  - **mode**: "static" = fixed interval, "dynamic" = adjusts based on changes, "smart" = background adaptive interval.
  - **value**: Interval in minutes for "static" mode.
  - **min/max**: Minimum and maximum interval in minutes (for "dynamic" or "smart").
  - **history_len**: Number of previous hashes to track for interval calculation.
- **compression_level**: Zstandard compression level (1–22).
- **compression_threads**: Number of threads for Zstandard compression (0 = auto).

---

## 4. Global Settings

The `global_settings` section defines defaults for all targets. Any target that does not explicitly set a field will inherit the corresponding global setting.

```yaml
global_settings:
  ram_dir: /dev/shm/ramifier         # optional, default: /dev/shm/ramifier or /tmp/ramifier
  max_backups: 3                     # default max number of backups
  interval:
    mode: static                     # default interval mode for targets
    value: 30                        # default static interval in minutes
    min: 5                           # minimum interval for dynamic/smart modes
    max: 100                         # maximum interval for dynamic/smart modes
    history_len: 5                   # hash history length for dynamic/smart modes
  compression_level: 3               # default Zstandard compression level
  compression_threads: 0             # default threads for compression (0 = auto)
```


---

## 5. Example: Multiple Targets

```yaml
global_settings:
  ram_dir: /var/compressed

targets:
  - name: project_a
    path: /home/user/project_a
    max_backups: 5
    interval:
      mode: static
      value: 60
  - name: project_b
    path: /home/user/project_b
    interval:
      mode: smart
      max: 300
      min: 60
```

---

## 6. Notes

- Make sure all paths exist and are directories.
- Ramifier will create backup directories automatically if they don’t exist.
- For optimal performance, store frequently accessed or small directories in RAM.
- Old backups are automatically cleaned up according to `max_backups`.
- Smart and dynamic intervals adapt to file changes to avoid unnecessary backups.

---