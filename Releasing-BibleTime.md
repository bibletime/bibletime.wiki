# Things to check before release
Here are some easy to miss things which should be verified before each release.
* **Your local repository is up to date!**
* Documentation should be up-of-date
* All "Tips of the Day" should be up-to-date
* Translations are pulled from Transifex (see [[Translation-Management]]).
* GitHub has your GPG public key you use for signing the release.
* All required commits have been pushed to GitHub and CI has finished successfully.
* The release version milestone in GitHub should have no open issues, except issues related to releasing, e.g. such as related to porting and packaging.


# Tips
* Write release announcements before doing the actual release. Note that these are slightly different for email/webpage/GitHub etc, e.g. you only need to say "_Hello!_" in some places; plain text vs HTML vs Markdown.


# Step 1. Do the release commit

**NB! For safety, do not push yet!**

1.  In `/CMakeLists.txt` Adjust `BT_VERSION_MAJOR`, `BT_VERSION_MINOR` and `BT_VERSION_PATCH` (but do NOT yet set `BT_VERSION_BUILD`).
   -  Values for `BT_VERSION_PATCH` may include a `_rc#` or `_beta#` suffix where `#` is a positive number. 

3. Do the commit:
   - `git add CMakeLists.txt && git commit -m 'Released 2.9 beta 1'`

4. Tag and sign the commit (prepend a `v` to the tag name):
   - `git tag -s -m 'Released 2.9 beta 1' v2.9_beta1 HEAD`


# Step 2. Generate archive and calculate checksums

First, the git commit numbers must be disabled in the release archive. To do this, uncomment the following line in `/CMakeLists.txt`:

```
#SET(BT_VERSION_BUILD "") # Temporarily uncomment this line for release procedures
```

Secondly, clean up obsolete strings from the translations so they won't be in the archive:

```
lupdate -no-obsolete src/ -ts i18n/messages/bibletime_ui*.ts
```

Next, do a dummy commit for the archive command:

```
git commit -a -m 'whatever'
```

**Do not push this!**

The following command generates `bibletime-2.9_beta1.tar.xz` and outputs its checksums (**NOTE THESE DOWN** to include them in the release announcement):

```
./archive.sh 2.9_beta1
```

Now reset the dummy commit:

```
git reset HEAD^
```


# Step 3. Test the archive

Now is the time to test whether BibleTime packaged in the archive builds and runs. This can be done using distribution-specific means, e.g. by writing a Gentoo ebuild for it. Things to test for:

- BibleTime builds properly
- BibleTime installs properly
  - Check whether all translations, pictures etc are present 
- BibleTime runs properly
- BibleTime's version number does not contain git revisions 


# Step 4. Push the commit and tag

Please make sure not to commit a `/CMakeLists.txt` with the `BT_VERSION_BUILD` line active, or the translations with the obsolete strings removed.

Use the following commands.

```
git push --atomic origin master v3.1_beta1
```

or

```
git push --atomic origin stable-3.0 v3.0.2
```


# Step 5. Upload the archive to github

The archive should be uploaded to the relevant tag at https://github.com/bibletime/bibletime/releases.

If releasing a new stable version, the uploaded archive should be made the default download target for platforms for which no binaries are provided (i.e. currently all except Windows and Mac).


# Step 6. Announce the release

After pushing the new release to GitHub, it should first be announced in the [bt-devel](http://www.crosswire.org/mailman/listinfo/bt-devel) mailing list and IRC (by changing #bibletime topic). See [[Public Relations]] for the list of other places which should be updated.
