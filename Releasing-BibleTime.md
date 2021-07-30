# Things to check before release
Here are some easy to miss things which should be verified before each release.
* **Your local repository is up to date!**
* Documentation should be up-of-date
* All "Tips of the Day" should be up-to-date
* Translations are pulled from Transifex (see [[Translation-Management]]).
* GitHub has your GPG public key you use for signing the release.

# Tips
* Write release announcements before doing the actual release. Note that these are slightly different for email/webpage/GitHub etc, e.g. you only need to say "_Hello!_" in some places; plain text vs HTML vs Markdown.

# Step 1. Do the release commit

**NB! For safety, do not push yet!**

1.  In `/CMakeLists.txt` Adjust `BT_VERSION_MAJOR`, `BT_VERSION_MINOR` and `BT_VERSION_PATCH` (but do NOT yet set `BT_VERSION_BUILD`).
   -  Values for `BT_VERSION_PATCH` may include a `_rc#` or `_beta#` suffix where `#` is a positive number. 
2. Add an entry to `/ChangeLog`, e.g:
   - `2011-09-19 Your Name <your.name@mail.provider.com>`
   - `    * Released 2.9 beta 1.`

3. Do the commit:
   - `git add CMakeLists.txt ChangeLog && git commit -m 'Released 2.9 beta 1'`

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
git push origin master && git push origin v2.12_beta1
```

or

```
git push origin stable-2.11 && git push origin v2.11.2
```

Note that while it may be possible to use `git push <remote> <branchname> <tagname>` instead of `git push <remote> <branchname> && git push <remote> <tagname>`, the latter is safer as it does not push the tag if pushing to the remote branch fails (e.g. because it has new commits).

# Step 5. Upload the archive to github

The archive should be uploaded to the relevant tag at https://github.com/bibletime/bibletime/releases.

If releasing a new stable version, the uploaded archive should be made the default download target for platforms for which no binaries are provided (i.e. currently all except Windows and Mac).

# Step 6. Announce the release via mailing lists and websites

New versions of BibleTime should first be announced in the [bt-devel](http://www.crosswire.org/mailman/listinfo/bt-devel) mailing list, immediately followed by an announcement on our website. Only then are announcements to made on IRC (by changing #bibletime topic), [Transifex](https://www.transifex.com/bibletime/) and elsewhere. See [[Public Relations]] for the list of other websites which should be updated.


## Announce message template

### Prelude

Subject: `BibleTime <NEW VERSION> released!`

```
Hello!
```

### Body

#### New series release

```
The BibleTime team is proud to announce the immediate availability of BibleTime version <NEW VERSION>, which is the first full release in the stable <NEW STABLE SERIES NUMBER> series of BibleTime.

All users of BibleTime are encouraged to upgrade, including users of the BibleTime version <OLD STABLE> series.

Changes since <LAST RC VERSION>:
  <LIST OF CHANGES>

Notable changes since <OLD STABLE VERSION>:
  <LIST OF CHANGES>
```

#### Stable series bugfix release

```
The BibleTime team is proud to announce the immediate availability of BibleTime version <NEW VERSION> which is the <NEW VERSION PATCH NUMBER> bugfix release in the stable <NEW VERSION MAJOR AND MINOR NUMBER> series of BibleTime.

All users of BibleTime are encouraged to upgrade, especially users still using BibleTime version <VERY OLD VERSION> or earlier.

Notable changes since <OLD VERSION>:
  <LIST OF CHANGES>
```

### Footer

```
The source code for BibleTime <NEW VERSION> can be found at:
  https://github.com/bibletime/bibletime/releases

<DETAILS OUTPUT FROM ./archive.sh>

Mac and Windows versions will also be uploaded soon. :)

Glory be to God and thanks to everyone who contributed to this release!


With best regards, and on behalf of the BibleTime team,
<YOUR NAME>
```

# Step 7. Update issues on GitHub

Update versions and milestones on our [issue tracker](https://github.com/bibletime/bibletime/issues). Update any bugs that need to be postponed. 
