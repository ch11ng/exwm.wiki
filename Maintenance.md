# Repositories

EXWM is part of GNU ELPA, while development takes place on GitHub.

## EXWM on Github

URLs:
  - https://github.com/ch11ng/xelb
  - https://github.com/ch11ng/exwm
  - https://github.com/ch11ng/exwm.wiki

## EXWM on GNU ELPA

URLs:
  - https://git.savannah.gnu.org/cgit/emacs/elpa.git/?h=externals/exwm
  - https://git.savannah.gnu.org/cgit/emacs/elpa.git/?h=externals/xelb
  - https://elpa.gnu.org/packages/exwm.html
  - https://www.emacswiki.org/emacs/ELPA

GNU ELPA hosts XELB and EXWM as *external* branches (`externals/xelb` and `externals/exwm` respectively).  GNU ELPA infrastructure builds a package each time the `Version:` field of the main source file is changed.

Note that GNU ELPA contributors (Emacs developers) commit changes from time to time.

The GNU ELPA repository is hosted on Savannah (https://savannah.gnu.org/projects/emacs).  In order to commit to the GNU ELPA repository the following is needed:

 1. Create a Savannah account
 2. Request becoming a member of the `emacs` group (*My Groups* -> *Request for Inclusion*).
    Might take a few days for membership to be granted.
 3. Add a SSH Key (*My Account Conf* -> *Authentication Setup* -> *Edit SSH Public Key*)
 4. Add the repository as a Git remote:

    (Skip this and see "Set up local checkouts" below.)

    ```sh
    git remote add elpa.gnu.org SAVANNAHUSERNAME@git.savannah.gnu.org:/srv/git/emacs/elpa.git -t externals/exwm
    ```

    Same for XELB.

# EXWM Testing Team

|   | general | client | floating | fullscreen | randr | systemtray |
| - | - | - | - | - | - | - |
| [@jaor](https://github.com/jaor) | ✓ ||||| ✓ |

# Merging contributions

Contributions usually come in the form of Pull Requests in GitHub.

 1. Review
 2. Test
 3. Check style (indentation, doc, etc.)
 4. Check copyright assignment or trivial tiny change
 5. Check commit messages (incl. `Copyright-paperwork-exempt: yes`)

Use the following commit message when merging Pull Requests (no reason other than consistency):

> Merge branch 'CONTRIBUTOR.github.com/BRANCH' into externals/exwm

# Releasing

 1. Create a commit increasing the value of the `Version:` field in `exwm.el`.
    The commit message should be `Bump version to 0.XY`.
 2. Tag the commit with the version number: `git tag 0.XY`
 3. Push to both GNU ELPA and ch11ng.github.org.  The tag should only be pushed
    to the latter.
    ```sh
    git push --dry-run ch11ng.github.com 0.XY:master 0.XY
    git push --dry-run elpa.gnu.org 0.XY:externals/exwm
    ```
    Drop `--dry-run` after review.
 4. Edit the `Changelog` header in the wiki home-page:

    ```markdown
    #### 0.XY
    <!-- ...................................................................... -->

    What's new:

    * Item 1
    * Item 2
    * ...

    Major fixes:

    * Item 1
    * Item 2
    * ...
    ```

 5. Create a GitHub Release
    - Go to https://github.com/ch11ng/exwm/releases
    - Choose tag: `0.XY`
    - Release title:
      > Bump version to 0.XY
    - Describe this release:
      > http://elpa.gnu.org/packages/exwm-0.XY.tar

# Check assignment

See https://www.gnu.org/prep/maintain/maintain.html#Copyright-Papers.

Ask for an account on Fencepost: https://www.gnu.org/software/README.accounts.html

Check name on copyright.list

The copyright clecks can check it for you while you don't have access to Fencepost:

> To: fsf-records@gnu.org
> Subject: Check whether papers have been received
>
> Dear GNU,
>
> I am maintaining the GNU ELPA package EXWM and would like you to confirm that
> the following person’s papers for GNU ELPA have been received:
>
>	NAME <EMAIL>
>
> Thank you in advance,
> MAINTAINER.

# Chores

* Copyright years shall be increased every year.  See http://git.savannah.gnu.org/cgit/emacs.git/tree/admin/notes/years.

# Commit messages

We follow Emacs commit message conventions.  See http://git.savannah.gnu.org/cgit/emacs.git/tree/CONTRIBUTE#Commit+messages.

# New maintainer

## Update maintainer field

Write your name and e-mail in the `Maintainer` field of `exwm.el`.

## Set up local checkouts

### EXWM

```sh
git init exwm; # create empty checkout
cd exwm;
git remote add elpa.gnu.org SAVANNAHUSERNAME@git.savannah.gnu.org:/srv/git/emacs/elpa.git -t externals/exwm; # add elpa remote
git remote add ch11ng.github.com git@github.com:ch11ng/exwm.git; # add github remote
git config --add remote.ch11ng.github.com.fetch '+refs/pull/*/head:refs/remotes/ch11ng.github.com/pull/*'; # fetch pull requests
git fetch --all
git checkout externals/exwm
```

### EXWM's Wiki

```
git clone git@github.com:ch11ng/exwm.wiki.git
```

### XELB:

```sh
git init xelb; # create empty checkout
cd xelb;
git remote add elpa.gnu.org SAVANNAHUSERNAME@git.savannah.gnu.org:/srv/git/emacs/elpa.git -t externals/xelb; # add elpa remote
git remote add ch11ng.github.com git@github.com:ch11ng/xelb.git; # add github remote
git config --add remote.ch11ng.github.com.fetch '+refs/pull/*/head:refs/remotes/ch11ng.github.com/pull/*'; # fetch pull requests
git fetch --all
git checkout externals/xelb
```

## Additional resources

- https://www.gnu.org/prep/maintain/maintain.html.
