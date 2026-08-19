include ../../Makefile.include LIBBLURAY-VERSION ../../download-files.include
DEPS = ../../Makefile.include LIBBLURAY-VERSION Makefile ../../download-files.include \
                                  001-darwinembed_DiskArbitration-revert.patch \
                                  002-darwin-dlopen_searchpath.patch \
                                  003-all-libxml_searchname.patch \
                                  004-win-remove-lib-version.patch \
                                  005-aarch64-java-arch.patch \
                                  006-all-hdmv-bc-compare.patch \
                                  007-all-navigation-angle-oob.patch \
                                  008-all-bdj-await-image-decode.patch \
                                  008-forward-1.0.2.patch \
                                  009-add-3D-subtitle-depth-plane-info.patch \
                                  010-seek-limit-seek-position-to-title-duration.patch \
                                  011-seek-fix-cut-off-starting-packet-after-seek.patch \
                                  tvos.patch

MESON_BUILD_TYPE=release

ifeq ($(DEBUG_BUILD), yes)
  MESON_BUILD_TYPE=debug
endif

# configuration settings
CONFIGURE = $(NATIVEPREFIX)/bin/python3 $(NATIVEPREFIX)/bin/meson setup \
  --prefix=$(PREFIX) \
  --libdir=lib \
  --buildtype=$(MESON_BUILD_TYPE) \
  -Denable_tools=false \
  -Dembed_udfread=false \
  . build

ifeq ($(CROSS_COMPILING), yes)
  CONFIGURE += --cross-file=$(PREFIX)/share/cross-file.meson
  export CC=$(CC_FOR_BUILD)
  export CXX=$(CXX_FOR_BUILD)
  export CFLAGS=$(CFLAGS_FOR_BUILD)
  export CXXFLAGS=$(CXXFLAGS_FOR_BUILD)
else
  export CC CXX CFLAGS CXXFLAGS
endif
export PKG_CONFIG_LIBDIR=$(PREFIX)/share/pkgconfig

ifeq ($(OS), osx)
  # java and ant are dependencies for bdjs
  export ANT_HOME=$(PREFIX)/share/ant
  export PATH:=$(PREFIX)/share/ant/bin:$(PATH)
endif

LIBDYLIB=$(PLATFORM)/build/src/$(BYPRODUCT)

all: .installed-$(PLATFORM)

.configured-$(PLATFORM): $(DEPS) | $(TARBALLS_LOCATION)/$(ARCHIVE).$(HASH_TYPE)
	rm -rf $(PLATFORM); mkdir -p $(PLATFORM)
	cd $(PLATFORM); $(ARCHIVE_TOOL) $(ARCHIVE_TOOL_FLAGS) $(TARBALLS_LOCATION)/$(ARCHIVE)
ifeq ($(OS),darwin_embedded)
	cd $(PLATFORM); patch -p1 -i ../001-darwinembed_DiskArbitration-revert.patch
endif
	cd $(PLATFORM); patch -p1 -i ../002-darwin-dlopen_searchpath.patch
	cd $(PLATFORM); patch -p1 -i ../003-all-libxml_searchname.patch
	cd $(PLATFORM); patch -p1 -i ../005-aarch64-java-arch.patch
	cd $(PLATFORM); patch -p1 -i ../006-all-hdmv-bc-compare.patch
	cd $(PLATFORM); patch -p1 -i ../007-all-navigation-angle-oob.patch
	cd $(PLATFORM); patch -p1 -i ../008-all-bdj-await-image-decode.patch
        cd $(PLATFORM); patch -p1 -i ../008-forward-1.0.2.patch
        cd $(PLATFORM); patch -p1 -i ../009-add-3D-subtitle-depth-plane-info.patch
        cd $(PLATFORM); patch -p1 -i ../010-seek-limit-seek-position-to-title-duration.patch
        cd $(PLATFORM); patch -p1 -i ../011-seek-fix-cut-off-starting-packet-after-seek.patch
ifeq ($(findstring appletv,$(TARGET_PLATFORM)),appletv)
	cd $(PLATFORM); patch -p1 -i ../tvos.patch
endif
ifeq ($(TARGET_PLATFORM),windows)
	cd $(PLATFORM); patch -p1 -i ../004-win-remove-lib-version.patch
endif
	cd $(PLATFORM); $(CONFIGURE)
	touch $@

$(LIBDYLIB): .configured-$(PLATFORM)
	cd $(PLATFORM)/build; $(NATIVEPREFIX)/bin/ninja -v

.installed-$(PLATFORM): $(LIBDYLIB)
	cd $(PLATFORM)/build; $(NATIVEPREFIX)/bin/ninja -v install
	touch $@

clean:
	$(NATIVEPREFIX)/bin/ninja -C $(PLATFORM)/build clean
	rm -f .installed-$(PLATFORM) .configured-$(PLATFORM)

distclean::
	rm -rf $(PLATFORM) .installed-$(PLATFORM) .configured-$(PLATFORM)
