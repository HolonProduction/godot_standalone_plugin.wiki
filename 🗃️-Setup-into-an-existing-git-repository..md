Using the content of this repository and adding your plugin to it is a simple way of setup. But if your plugin already lives in its own git repository this is not a good option. Instead you can merge this repository into your own.

First you should add this repository as new remote to your local repository.
```shell
> git remote add godot_standalone_plugin https://github.com/HolonProduction/godot_standalone_plugin.git
```

Now you need to fetch it. This will not change your master branch.
```shell
> git fetch godot_standalone_plugin
```

Next you will merge this packages master branch with your current branch.
```shell
> git merge --allow-unrelated-histories --squash godot_standalone_plugin/master
```
The `--allow-unrelated-histories` is needed because both branches do not share the same history. Using the `--squash` flag will stage all changes instead of merging them. Therefore you can add the plugin in one commit without keeping the commits from this repository.  

After the above command git may prompt you with a list of conflicts which you need to resolve. In most cases it is the correct solution to keep the original versions from your branch but there are some things that should be included.
- `.gitignore`
```gitignore
export/  # Keep this or replace it with your own folder where you store exported versions.
generated/
override.cfg
```

- `project.godot` (you can also change the project settings in the Godot editor after keeping your version)
```ini
[application]

run/main_scene="res://ui/ui.tscn"
run/low_processor_mode=true

[display]

window/subwindows/embed_subwindows=false
```

After resolving all confilcts you are ready to commit (don't forget to `git add` all files with resolved conflicts before).

```shell
> git commit -m "Add standalone_plugin."
```

Now you are ready to continue with the setup steps from `README.md` :tada:

> **Note:** you can also update the package in this way. But remeber, that you need to copy changes from `standalone_plugin/editor.gd` manually.