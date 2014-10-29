## Prelude
These notes are intended to complement the online resources provided by Galois.
Hopefully over time the value of this wiki will reduce to being merely a slightly gentler introduction to the topic than that provided by the offical project online.  As of today, however, without some very useful offline inputs from the project team, and a fair bit of experimentation, it would be quite hard going to get to a working demo WebServer.

### HaLVM - The Label On The Tin
HaLVM ([project home](https://galois.com/project/halvm/)) allows Haskell coders to build Xen virtual machines simply by writing basic Haskell, and provides a complete cabal build system which enables almost all of the hackage library to be imported directly.  The obvious missing elements in core HaLVM are (unsurprisingly) IO - e.g. network or file system.  And, most other OS specific services.  What it does provide is the full GHC runtime, including support for concurrency and GHCs green threads.
### HaLVM + HaNS
So, you want to talk to your HaLVM VM?
Well, it turns out that I lied (only a little) when I said HaLVM does not provide network capabilities.  Actually it does - as long as you are happy to read and write raw ethernet packets directly, right down to the MAC header level.
However, if you want to build e.g. the 'HighLevel' example WebServer app included in the HaLVM git repo, you're going to need to install and build some more code, and not all of it from Hackage!  The networking extra is called HaNS ([git repo](https://github.com/GaloisInc/HaNS)).  But, much more on this later.
### Prerequisites
#### Stuff
**PC** - You're going to need a PC which can run Xen (duh).  Almost any recent laptop will do - I use 4+ year vintage Acer and Lenovo, 2GB is fine unless you want to run full-fat VMs.  Then: 4GB.  There are some processor specific requirements for Xen, and on some machines BIOS switches which need to be flipped, however you can find all of this easily on Google, and just attempting to install Xen from your distro package manager will very quickly either work, or not.  Note: only PVM capability is needed, not HVM.  My Acer, for example, can't run HVM (so could not run Windows under Xen).
Additionally, your PC is also going to be building a complete instance of GHC (and maybe Xen, too), so more speed is good.  Expect over an hour to build GHC on machines like mine.

**OS** - (**_Distro!_**) - Galois state they use Fedora.  I've had success with both Fedora (20) and Ubuntu (14.4).  More on this later.  Note: as you are going to be running Xen, there is a presumption of some flavour of Linux, rather than Windows or Mac/OS-X.
As you're likely to be messing at a fairly deep level with the machine in terms of network setup and versions of compilers, etc., it's probably best to dedicate a machine that you don't care about wiping.

#### Knowledge and experience
First, learn Haskell, and something about Cabal and the ghc package system.  To the point where you understand the output of `cabal list --installed`, `ghc-pkg list`, where the packages are stored, and how to wipe them clean and start again.  Your level of Haskell otherwise does not need to be too high!  Though it would be interesting to know why you would bother, if you aren't going to write some reasonably interesting things.

Second, learn enough about Xen that you can build a VM which can talk to the internet in your working environment.  This is non-trivial, especially in terms of networking, for those not already well versed in the art.  However, if you know how to configure bridges, enable IP packet forwarding, and set-up NAT with iptables then you will be fine.  Oh, and how to configure DHCP and DNS (dnsmasq, probably).  And oh again, how to disable/work-around/understand NetworkManager.

Third, the stuff about Linux networking, and networking in general, is really quite different to Xen.  So it's a third point, really.  (But, if you are happy with a Haskell VM that can only _write_ to the console (not even _read_), then don't worry about any of this networking stuff.)

### Gotchas
_(dynamic list - current as of October 2014)_

**parallel make (make -j)**
Don't use it to build HaLVM.  It doesn't work, and produces incomprehensible error messages.
Also, avoid re-running make, either at the top level or in HaLVM/halvm-ghc.  Again - bad things may happen, and it requires a deeper level of understanding than you need for the rest of this task to understand and fix/avoid them.  Once you've got a clean build of HaLVM you probably won't want to build it again for weeks or months... so take the time to get it to run clean.

**ghc/cabal version NOT cabal version 1.20** - HalVM builds a complete new instance of ghc, from a fork by galois from haskell.org's git clone. Currently it builds based on ghc 7.8.3.  However, the _cabal tool_ used with the cross-compiler is still the one from the underlying, bootstrap, ghc tool-set.  The gotcha is that the latest versions of Cabal/cabal-install DO NOT WORK when used to build HaLVM libraries.  This means that you should
1. be very sure which versions of cabal you have installed (use 1.16, not 1.18 or 1.20)
2. be carefull NOT to update Cabal/cabal-install
In practice, haskell platform or a direct install from haskell.org (of 7.6.3) should work.  Your distro package MAY also work, but note that e.g. Fedora 20 installs verions of alex/happy which are too old.  Either rebuild them using cabal-install, or simply ignore Fedora RPMs and use the haskell.org binaries.


**Additional HaNS library components**  The link provided above to HaNS on github is NOT sufficient to build a complete network stack for the WebServer example (though it IS enough to get the TCP and DHCP functions up).  You also need two other libraries - the full set is at:
* http://github.com/GaloisInc/HaNS
* http://github.com/GaloisInc/network-hans
* http://github.com/acw/HTTP


**HaNS - halvm install process**
The HaLVM version of cabal utility is halvm-cabal.  It behaves just like 'cabal', in fact it is a shell-script wrapper around cabal.  The gotcha is that you cannot do 'halvm-cabal install' to build the HaNS libraries.  The reason for this is that 'cabal install' tries to build all executables, as well as libraries, and HaNS comes with some sample apps which cannot be build for the HaLVM (because they use Linix specific libraries).  The simple fix is to use the sequence 'cabal configure'/'cabal build'/'cabal copy'/'cabal register', and **NOTE** any cabal flags e.g. -fHaLVM need to go on the 'cabal configure' step.


**HaNS cabal issues**
This one is quite minor, but still needs to be done for build to work.
The file hans.cabal use an 'OS' flag to enable the correct dependencies, targets, etc.  However, this flag does not work, so the cabal file needs editing to use a flag ('-fHalVM') instead.


**Xen network device - TCP and UDP checksum offload**
A correctly built VM may fail to work at network level, the apparent symptom is that the VM sees none of the packets destined for it.  This behaviour will consistently occur in cases where the network traffic is flowing over virtual links, e.g. from the VM to the host (dom0).  In the case of the example WebServer app the inital DHCP dialogue fails and the VM never gets an IP address.  However, if bridging is configured to a real physical network, with DHCP server and other endpoints on other machines the problem will not be seen (though direct commnication from the host will still not work).
The only resolution at this time appears to be to disable receive checksums in the HaLVM network stack (in HaNS/src/Hans/Layer/Udp.hs, ~/Tcp/Handlers.hs.  Comment out the line like 'guard (validateUdpChecksum src (ip4DestAddr ip4) bs)', similar for TCP.  Or don't use this configuration, which is not practical if you want to carry your dev enviroonment around with you!

**Enable Xen debug console**
HaLVM and HaNS make use of both Xen console for text output and the 'Xen debug console'.  The regular console is addressed as stdout, e.g. using functions like putStrLn.  This output channel works as expected, but requires the console to be attached, e.g. 'xl create -c', and perhaps in some circumstance output may be missed.  It's also implied there might be some impact e.g. performance or concurrency, however I don't know if this is really true.
The alternative uses the function 'writeDebugConsole', and some of the samples and libraries use this liberally.  The 'gotcha' is about making this work.  _(BTW, when it DOES work you will see the text strings written by issuing 'xl dmesg'.)_  
There are two stages to enabling guest debug logging:

1. Obtain and run a debug version of Xen.
2. At host boot time enable in Xen the guest log level 'ALL'

Here is how to do both these things:

1. Install a debug version of Xen.  Galois/HalVM suggests using the RPM build process, however I found it easier to grab the release version tarball from the Xen project website and build it directly.  Either way, there are a ton of dependencies.  The dark secret on how to actually build the debug version is hidden (in plain view!) in the HaLVM source tree, in HaLVM/src/HALVMCore/Hypervisor/Debug.hs.  I.e., 'build with "make verbose=y world" and then install with "make verbose=y install"'  Note, you can safely install the new xen.gz binary into /boot/..., over or along side the stock xen.gz which your distro install will have done for you.  In my case, I got the latest Xen (4.4.1), as a free upgrade, when I did this.  Whether this is safe (mixing xen binary versions with older xend/xl stuff I don't know - but it worked for me.

2. Enable the guest logging.  This is a 'command line parameter' for Xen, and it needs to go into the appropriate grub file.  The line is 'guest_loglvl=all'.  On Ubuntu, edit /etc/default/grub.d/xen.cfg to include the line 'GRUB_CMDLINE_XEN_DEFAULT="guest_loglvl=all"', and run update-grub2.  On Fedora I just edit the file /boot/grub2/grub.cfg and look for the lines 'multiboot /xen.gz placeholder   ${xen_rm_opts}'.  Make sure you catch all of them!  I'm sure there is a better way, but I've not looked...)

**HaNS - Broken sample code**

The sample code in HaNS/example does not build for HaLVM.  It calls library functions which are not currently provided.  Since equivalent sample code elsewhere does work, the sample code in this directory should just be ignored (dhcp.hs, WebServer.hs,test.hs).

## Step-by-step instructions
#### Summary
1. prepare the build and VM host (Xen+ghc+ghc build tools (cabal-install, alex, happy, hscolour)
1. build HaLVM core
 1. clone HalVM recursively
 1. top level make / make install
 1. verify working toolchain (build simple example app)
3. build HaNS libraries
 1. git clone ...
 2. apply minor fixes
 3. cabal 'build/install' libraries
 4. build and test working demo app in HaLVM tree

#### 1. prepare the build and VM host
**Haskell**

Choose your preferred method to install ghc, probably ghc 7.6.3 (but NOT ghc 7.8.3 with cabal 1.20)

_Note: haskell.org 'requires' different versions of Cabal for different versions of compiler, and specifies Cabal 1.20 for ghc 7.8.x.  Hence, to avoid the later version of Cabal you should, to be safe, also avoid the later versions of ghc._

The installation options are

1. distro 'plain', e.g. [ yum install / apt-get ] install ghc alex happy
2. distro 'haskell-platform', e.g. apt-get install haskell-platform
3. haskell.org binary tar ball
4. haskell.org source or haskell-platform source

Of these (2) is simplest, and should bring all of the required utilities and libraries.  However, (3) is hardly more complex and provides a little more certainty.  However, the 1.16.1 cabal-install tarball needs it's 'bootstrap.sh' script tweaking, and on some distros (e.g. Fedora..., you have to manually symlink a library (libgmp.so.xxxx). ON the other hand, with option (2) you may need to update the version of alex/happy (e.g. in Fedora 20), so no route may be completely hands-free. ( (4) is horrible and provides no benefit I can see, especially as it needs a pre-existing ghc to bootstrap itself! )

_My choice: (3) (install from binaries)._

Once installed, check with 'ghc --version' and 'cabal --version'.

Expect: ghc 7.8.3, cabal-install 1.16.02 (Cabal 1.16.0)

Tip:  if you install from binaries you can use ./configure --prefix to specify the location of the binaries, libraries, etc, which can simplify matters when you want to reinstall.  I use /opt/ghc here, and /opt/HaLVM for the HaLVM install.

**Xen**
To get started use the distro provided version. (Simply yum install xen/apt-get install xen-system-amd64).  Fedora 20 gives you Xen 4.3, Ubuntu 14.4 gives you Xen 4.4.  They both work for this purpose.  Boot into the Xen hypervisor and run 'xl info' to check that Xen really is running and the xl toolchain available.  Only consider installing xen from source if you need to get the guest console logging working.

**Baseline Xen guest configuration**
Ensure that you can start a VM using the 'xl' command line tools and basic configuration file format, and that the guest VM achieves network connectivity to at least the host machine, but ideally also to other servers and/or the internet.  Since the HaLVM example apps use DHCP to acquire network addresses, it would be sensible to setup a DHCP server and verify that your test VM (Linux or Windows) can successfully acquire an IP address.  Familiarise yourself with the basic 'xl' commands: info, dmesg, list, create, destroy with the test VM, and ideally also with packet tracing utilities on the chosen network interfaces (e.g. 'tshark -i xenbr0'.  Also, notice the transient interfaces which are created while the guest VM is running ('ifconfig vif-?.?').

#### 2. build HaLVM core
**2.1 clone HalVM recursively**

`git clone http://github.com/galoisinc/HaLVM.git --recursive`

**2.2 top level make / make install**

install the required headers and libraries:

`apt-get install -y libgmp10-dev zlib1g-dev git autoconf ncurses-dev libxen-dev libtool haskell-platform curl`

`cabal update` (HaLVM build will try to do an install, and fail if cabal-setup is not already initialised)

Do the build (take a stroll once the make phase has been running for a couple of minutes).

`cd HaLVM && autoconf && ./configure --enable-gmp --prefix /opt/HaLVM && make && make install`  Caution: _don't even think_ of setting make to parallel build mode (-j option). And, make sure you have got permissions on the target (e.g. /opt/HaLVM), for the install!)

**2.3 verify working toolchain (build simple example app)**

Verify build success - first just run `halvm-ghc --version` from the target /bin directory.
Then, add the target /bin directory to your $PATH, and try to build one of the simple samples:

`PATH=/opt/HaLVM/bin:$PATH export PATH`

`cd HaLVM/examples/Core/GetIdTest/`

`make`

With only a little luck you should now have a very simple Xen kernel - GetIdTest.  The Makefile here also knows how to run the kernel - just do a `make run`.  If it fails on first run, give another try, especially if you see an error like 'failed to free memory for the domain' - sometimes the Xen hypervisor needs to work hard to take back some memory from the host (dom0).  Especially if it has just finished doing a big build  ;-) .

#### 3. build HaNS libraries

**3.1. git clone**

`git clone http://github.com/GaloisInc/HaNS`

`git clone http://github.com/GaloisInc/network-hans`

`git clone http://github.com/acw/HTTP`


**3.2. apply minor fixes**

**3.3. cabal 'build/install' libraries**

`PATH=/opt/HaLVM/bin:$PATH export PATH`

`halvm-cabal update && halvm-cabal install cereal fingertree monadLib random mtl parsec network-uri` Or, just run the cabal configure step below, which will tell you when these libraries are needed...

Now, build the libraries - the order matters, each is dependent on the previous:

`for d in HaNS network-hans HTTP ; do cd $d ; halvm-cabal configure -f HaLVM && halvm-cabal build && halvm-cabal copy && halvm-cabal register ; cd .. ; done`

**3.4. build and test working demo app in HaLVM tree**

`PATH=/opt/HaLVM/bin:$PATH export PATH`

`cd HaLVM/examples/Highlevel/Webserver/`

`halvm-cabal install blaze`

`make`

`make run`

If you have a working network, including DHCP server, you should see something like this:

>Parsing config from WebServer.

>Found 1 NIC

>  00:16:3e:14:f3:6c

>Starting server on device 00:16:3e:14:f3:6c

>Device 00:16:3e:14:f3:6c has IP 192.168.1.69

Obviously, the actual IP address assigned will differ!  Open the IP address shown in a browser, and you should see some thing like this:
![Hello Web World](https://pbs.twimg.com/media/B09YIOkIUAAzTsS.png)