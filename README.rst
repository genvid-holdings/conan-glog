GLog to Conan
=============

This repo is a wrapper around the GLog open source repo in order to make it a Conan package.
It does not contains a CMakeList file as it is downloaded with the sources.

If you want to build with clang, you can use the provided recipe with the following command:
``conan create . glog/0.3.4+da816ea@genvidtech/1.14.0 --test-folder=None -pr .\conan_profiles\clang_windows``

Note that you might have to adjust the paths in the recipe specific on your system.
