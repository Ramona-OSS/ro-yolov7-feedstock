About ro-yolov7-feedstock
=========================

Feedstock license: [BSD-3-Clause](https://github.com/ramona-oss/yfs-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/ramonaoptics/ro_yolov7

Package license: GPL-3.0-only

Summary: Ramona Optics' fork of YOLOv7, a real-time object detector

Development: https://github.com/ramonaoptics/ro_yolov7

Current build status
====================


<table><tr>
    <td>All platforms:</td>
    <td>
      <a href="https://github.com/ramona-oss/yfs-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/ramona-oss/yfs-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-ro--yolov7-green.svg)](https://anaconda.org/ramonaoptics/ro-yolov7) | [![Conda Downloads](https://img.shields.io/conda/dn/ramonaoptics/ro-yolov7.svg)](https://anaconda.org/ramonaoptics/ro-yolov7) | [![Conda Version](https://img.shields.io/conda/vn/ramonaoptics/ro-yolov7.svg)](https://anaconda.org/ramonaoptics/ro-yolov7) | [![Conda Platforms](https://img.shields.io/conda/pn/ramonaoptics/ro-yolov7.svg)](https://anaconda.org/ramonaoptics/ro-yolov7) |

Installing ro-yolov7
====================

Installing `ro-yolov7` from the `ramonaoptics` channel can be achieved by adding `ramonaoptics` to your channels with:

```
conda config --add channels ramonaoptics
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install ro-yolov7
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install ro-yolov7
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add ro-yolov7
# for installing globally
pixi global install ro-yolov7
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `ro-yolov7` available on your platform:

<details>
<summary>With conda</summary>

```
conda search ro-yolov7 --channel ramonaoptics
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search ro-yolov7 --channel ramonaoptics
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search ro-yolov7 --channel ramonaoptics
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search ro-yolov7 --channel ramonaoptics

# List packages depending on `ro-yolov7`:
mamba repoquery whoneeds ro-yolov7 --channel ramonaoptics

# List dependencies of `ro-yolov7`:
mamba repoquery depends ro-yolov7 --channel ramonaoptics
```

</details>




Updating ro-yolov7-feedstock
============================

If you would like to improve the ro-yolov7 recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`ramonaoptics` channel, whereupon the built conda packages will be available for
everybody to install and use from the `ramonaoptics` channel.
Note that all branches in the ramona-oss/ro-yolov7-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@hmaarrfk](https://github.com/hmaarrfk/)

