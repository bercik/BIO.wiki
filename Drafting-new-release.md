Here are steps to create and publish new release:

1. Be sure that you are on `develop` branch.
2. Change version number in `bio_shared` project, `/pl/rcebula/Constants` class, `VERSION_STRING` field.
3. Change version number in `installer/install.xml` file under `<appversion>` tag.
4. `git checkout master` and `git merge develop`.
5. Recompile `bio_shared`, `bioc` and `bio` projects.
6. Go to `installer/` catalog and run `copy_res_and_create_installer.sh` script. It will create `bio_installer.jar` file.
7. Go to github.com page, click `Draft a new release` button under `releases` tab. In `Tag version`  type same version as in `VERSION_STRING` preceded by letter v. Describe new features and fixes. Attach `bio_installer.jar` as binary. Click `Publish release`.