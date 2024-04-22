Agenda
------
* How does a Max object work?
* Shell, Git and GitHub
* Additional tools
* What is a Max package?
* Action: Clone the repository
* DSP and Max interface separation
* Code review: initial repository
* Onepole filter theory
* Action: Create the onepole DSP
* Action: Create the Max interface
* Didn't we forget something?

How does a Max object work?
---------------------------
* Max object
    * inlets
    * outlets
    * arguments
    * messages
    * attributes
* help patcher
* object reference

Shell, Git and GitHub
------------------------
* Cloning a repository
* Working with Git submodules
* Using the GitHub Wiki

Additional tools
----------------
* C++ compiler (MSVC, Xcode clang)
* Min-API
    * wrapper around the Max SDK
    * interface to compile objects that Max can instantiate and send and receive data from
* CMake build system
* Max CMake Modules
    * alternative to the Min-Devkit
    * modern, simple, robust
* Max 8

What is a Max package?
----------------------
-> Packages are a convenient means of bundling objects, media, patchers, and resources for distribution.

[About Packages](https://docs.cycling74.com/max8/vignettes/packages)

Clone the repository
--------------------
* Clone recursively
* Checkout via git tags

DSP and Max interface separation
--------------------------------
* DSP should work separately
* Max interface wraps the DSP
* Max interface is in control

Code review: initial repository
-------------------------------
-> How was the initial package created?

Onepole filter theory
---------------------
$$y(n)=a_0x(n)-b_1y(n-1)\tag{1}$$

$$\omega_c=2\pi\frac{f_c}{f_s}\tag{2}$$

$$a_0\approx1-e^{-\omega_c}=1-\theta_c\tag{3}$$

$$b_1=1-a_0=-\theta_c\tag{4}$$

$$\theta_c=e^{-\omega_c}=e^{-2\pi\frac{f_c}{f_s}}\tag{5}$$

-> onepole.gendsp

Create the onepole DSP
----------------------
-> `git checkout tags/dsp0`
...
-> `git checkout tags/dsp5`

Create the Max interface
------------------------
-> `git checkout tags/min0`
...
-> `git checkout tags/min3`

Didn't we forget something?
---------------------------
* parameter smoothing
* unit testing
