# This fork

This repository is a fork of [godotengine/godot-cpp](https://github.com/godotengine/godot-cpp). It has two long-lived branches:

- `master` mirrors upstream's `master` untouched. It carries no commit of ours and is only ever fast-forwarded from godotengine/godot-cpp, by `.github/workflows/svge-sync-upstream-main.yml` (daily, or by hand). Upstream's workflows are disabled on this fork; only the sync runs.
- `svge-main`, the default branch, is [migeran/godot-cpp](https://github.com/migeran/godot-cpp) at `ace561a2` plus this file and the sync workflow. Builds that use this fork pin a commit on `svge-main`.

## What `svge-main` carries

migeran's LibGodot lifecycle extensions for godot-cpp, five commits by Gergely Kis and Gabor Pal Korom (to 31 October 2025) on upstream's `e83fd09` (synced with Godot 4.5-stable): support for godot-cpp's deinit under LibGodot, callable hash and comparison fixes, MethodBind pointers no longer cached statically, a crash fix in `wrapped.cpp`, and updated method names. They are unchanged, with their original authors and hashes. Licence: MIT, as godot-cpp (`LICENSE.md`).

## Moving to a later godot-cpp

Rebase the five commits onto the new upstream point on a new branch, and move `svge-main` there once the builds that use it pass. Before the old head is replaced, tag it, so a build that pins it can still fetch it.

A change offered upstream goes in a pull request from a topic branch cut from upstream's `master`.
