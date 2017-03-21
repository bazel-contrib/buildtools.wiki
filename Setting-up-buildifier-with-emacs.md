To automatically run buildifier when emacs saves a BUILD file, add the following to your `~/.emacs` file:

```lisp
(add-hook 'after-save-hook
          (lambda()
            (if (string-match "BUILD" (file-name-base (buffer-file-name)))
                (progn
                  (shell-command (concat "/path/to/buildifier/bazel-bin/buildifier/buildifier " (buffer-file-name)))
                  (find-alternate-file (buffer-file-name))))))
```

Replace `/path/to/buildifier/bazel-bin/buildifier/buildifier` with the actual path to your buildifier binary.

Reload your `.emacs` file to pick up the change with `M-x load-file RET RET` (this reloads the default file: `~/.emacs`).