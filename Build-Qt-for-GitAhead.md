Because GitAhead uses Qt under the terms of the LGPL license, you have
the right to tweak and replace the Qt libraries with your own build
of Qt. We recommend starting from the gitahead branch of this fork
and it's associated qtbase submodule fork to get any modifications
that have not yet made their way into upstream Qt. If any of these
directions are broken or unclear, please contact us at
support@gitahead.com.

#### Install dependencies (Win):
    # Install Perl (e.g. Strawberry Perl or ActiveState Perl).
    # Add perl.exe to PATH (if it wasn't added by the installer).

#### Build OpenSSL (Win):
    # Get latest OpenSSL.
    cd path\to\openssl
    perl Configure VC-WIN64A
    ms\do_win64a
    nmake -f ms\ntdll.mak

#### Get Qt and submodules:
    git clone https://github.com/stinb/qt5.git
    cd path/to/qt5
    git checkout gitahead
    git submodule init qtbase qttools # at least these submodules
    git submodule update

#### Build Qt (Mac):
    ./configure -developer-build -nomake examples -nomake tests -no-openssl -securetransport -no-dbus -opensource
    make

#### Build Qt (Win):
    configure -developer-build -nomake examples -nomake tests -no-opengl -opensource OPENSSL_LIBS="-llibeay32 -lssleay32" -I path\to\openssl\inc32 -L path\to\openssl\out32dll
    nmake

#### Install libraries (Mac):
    # Copy frameworks from path/to/qt5/qtbase/lib into the same directory as the GitAhead.app bundle.
    # These frameworks will be loaded instead of the ones inside of the GitAhead bundle.

#### Install libraries (Win):
    # Copy DLLs from path\to\qt5\qtbase\lib in place of the ones in the GitAhead directory.