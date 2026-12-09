PORTNAME=	cde
PORTVERSION=	${COMMIT_DATE}
PORTREVISION=	1
CATEGORIES=	x11
CPPFLAGS+=	-I${LOCALBASE}/lmdb0/include \
		 -I${LOCALBASE}/include/freetype2
LDFLAGS+=	-L${LOCALBASE}/lmdb0/lib
CONFIGURE_ENV+=	PKG_CONFIG_PATH=${LOCALBASE}/lmdb0/libdata/pkgconfig
.if !defined(MASTERDIR)
PKGNAMESUFFIX=	-devel-open-motif
.endif

MAINTAINER=	JohnGrimmReaper@disroot.org
COMMENT=	Common Desktop Environment
WWW=		https://sourceforge.net/p/cdesktopenv/wiki/Home/

USE_GITHUB=	yes
GH_ACCOUNT=	johngrimmreaper
GH_PROJECT=	cdesktopenv
GH_TAGNAME=	6bdd23b24bcc7c58c03795a86e6cea72d4e5a8c6
COMMIT_DATE=	2026.12.09

LICENSE=	LGPL21

CONFLICTS_INSTALL=	cde cde-devel

BROKEN_i386=		cannot bind to a temporary of type va_list

WRKSRC_SUBDIR=	${PORTNAME}

BUILD_DEPENDS=	ksh93:shells/ksh			\
		bdftopcf:x11-fonts/bdftopcf		\
		mkfontscale>=0:x11-fonts/mkfontscale	\
		${LOCALBASE}/libdata/pkgconfig/fontconfig.pc:x11-fonts/fontconfig \
		${LOCALBASE}/libdata/pkgconfig/freetype2.pc:print/freetype2 \
		onsgmls:textproc/opensp \
		xrdb:x11/xrdb \
		sessreg:x11/sessreg \
		autoconf>=2.71:devel/autoconf \
		autoconf-archive>=0:devel/autoconf-archive
RUN_DEPENDS=	ksh93:shells/ksh			\
		${LOCALBASE}/bin/fc-cache:x11-fonts/fontconfig \
		${LOCALBASE}/libdata/pkgconfig/freetype2.pc:print/freetype2 \
		xrdb:x11/xrdb \
		xset:x11/xset \
		sessreg:x11/sessreg
LIB_DEPENDS=	liblmdb0.so:databases/lmdb0 \
		libXft.so:x11-fonts/libXft \
		libXm.so.4:x11-toolkits/open-motif

USES=		autoreconf:build cpe iconv gmake jpeg libtool perl5 \
		pkgconfig shebangfix tcl:86 xorg
SHEBANG_LANG=	pl
SHEBANG_FILES=	programs/dtinfo/tools/bin/ccdate \
		programs/dtdocbook/tcl/docbook.tcl
DT_PREFIX=	${PREFIX}/dt
USE_LDCONFIG=	${DT_PREFIX}/lib
USE_RC_SUBR=	dtcms dtlogin
USE_XORG=	ice sm x11 xau xdmcp xext xinerama xmu xscrnsaver xpm xt

CPE_VENDOR=	common_desktop_environment_project
CPE_PRODUCT=	_common_desktop_environment

GNU_CONFIGURE=	yes
GNU_CONFIGURE_PREFIX=	${DT_PREFIX}
GNU_CONFIGURE_MANPREFIX=	${DT_PREFIX}/share
MANDIRS=	${DT_PREFIX}/share/man
INFODIR=	${DT_PREFIX}/share/info
CONFIGURE_ARGS=	--with-tcl=${LOCALBASE}/lib/tcl8.6 MAKE="gmake" \
		--enable-german \
		--enable-italian \
		--enable-french \
		--enable-spanish \
		--enable-japanese \
		--with-cde-config-dir=${DT_PREFIX}/etc \
		--disable-dtterm-setuid \
		--disable-dtappgather-setuid \
		--disable-dtsession-setuid
MAKE_ARGS+=	PERL=${PERL} "LOCAL_LDFLAGS=${LDFLAGS}"
MAKE_JOBS_UNSAFE=yes
MAKE_ENV=	MOTIFLIB="-L${LOCALBASE}/lib -lXm" \
		MALLOC_CONF=junk:false \
		IFFEFLAGS=-d1
#	IFFEFLAGS=-d1 is default for Linux builds. We do it here too.
SUB_FILES=	pkg-message
CFLAGS+=	-O -Wno-register -Wno-incompatible-function-pointer-types \
		-Wno-implicit-function-declaration \
		-DSHOPT_DYNAMIC=1
#		SHOPT_DYNAMIC=1 fixes a symbol not found problem.
LDFLAGS+=	-z muldefs #--allow-multiple-definition

CFFILES=	Xaccess Xconfig Xfailsafe Xreset Xservers Xsetup Xstartup \
		sys.dtprofile

pre-configure:
	@cd ${WRKSRC} && ./autogen.sh

post-patch:
	@if [ -f /usr/include/iconv.h ]; then \
	    ${REINPLACE_CMD} -e 's!^[[:space:]]*const char .ip = (const char .) .bp!char *ip = *bp!' \
	    ${WRKSRC}/programs/dtmail/libDtMail/Common/Session.C \
	    ${WRKSRC}/programs/dtmail/libDtMail/RFC/RFCBodyPart.C; \
	fi
#	The below is to resolve an issue introduced by upstream that
#	causes it to search ${LOCALBASE}/include for headers in
#	precidence over those provided by the tarball.
	@${FIND} ${WRKSRC}/programs/dtksh/ksh93/src -type f -name Mamfile | ${XARGS} ${REINPLACE_CMD} -E 's/(exec - \$$\{CC\}) \$$\{mam_cc_FLAGS\} \$$\{CCFLAGS\}(.*) -c (.+)$$/\1\2 \$${mam_cc_FLAGS} \$${CCFLAGS} -c \3/'

# From shells/ksh93
	@${REINPLACE_CMD} -e 's|SF_FLAGS|SFIO_FLAGS|g' \
		${WRKSRC}/programs/dtksh/ksh93/src/lib/libast/include/sfio*.h  \
		${WRKSRC}/programs/dtksh/ksh93/src/lib/libast/sfio/*.c \
		${WRKSRC}/programs/dtksh/ksh93/src/lib/libast/sfio/*.h

# Needed for armv6
	@${REINPLACE_CMD} -e 's|__va_copy|va_copy|g' \
		${WRKSRC}/programs/dtksh/ksh93/src/lib/libast/hash/*.c \
		${WRKSRC}/programs/dtksh/ksh93/src/lib/libast/sfio/*.c \
		${WRKSRC}/programs/dtksh/ksh93/src/lib/libast/string/*.c

# Remaining hardcoded paths in resources, examples and legacy source.
# configure.ac honors GNU_CONFIGURE_PREFIX and --with-cde-config-dir.
	@${FIND} ${WRKSRC} -type f ! -path doc/common \
		! -path ${WRKSRC}/configure.ac | \
		${XARGS} ${REINPLACE_CMD} -e \
		's|/usr/dt|${DT_PREFIX}|g ; \
		s|/etc/dt|${DT_PREFIX}/etc|g'

post-install:
	@${INSTALL_DATA} ${WRKSRC}/lib/pam/libpam/pam.conf \
		${STAGEDIR}${PREFIX}/etc/pam.d/cde.conf
	@${ECHO_CMD} MANPATH /usr/local/dt/share/man >  ${STAGEDIR}/${PREFIX}/etc/man.d/cde.conf
	@${FIND} ${STAGEDIR}/${DT_PREFIX} -type f -exec ${SH} -c '${STRIP_CMD} {} > /dev/null 2>&1' \;
	@${FIND} ${STAGEDIR}/${DT_PREFIX} -type f -name '*.bak' -delete
	@${FIND} ${WRKSRC}/examples -type f -name '*.bak' -delete
	cd ${WRKSRC} && ${COPYTREE_SHARE} examples ${STAGEDIR}${DT_PREFIX}/share
	@${CHMOD} ${BINMODE} ${STAGEDIR}${DT_PREFIX}/share/examples/template/TemplateNew \
		${STAGEDIR}${DT_PREFIX}/share/examples/template/TemplateOpen \
		${STAGEDIR}${DT_PREFIX}/share/examples/template/TemplatePrint
	@cd ${STAGEDIR}/${DT_PREFIX}; ${LN} -sf share/examples
	# Only a problem on armv7 so far
	${FIND} ${STAGEDIR}/${DT_PREFIX} -type f -name 'ecp.*' -delete
.for f in ${CFFILES}
	@${MV} ${STAGEDIR}${PREFIX}/dt/config/${f} ${STAGEDIR}${PREFIX}/dt/config/${f}.sample
.endfor

.include <bsd.port.mk>
