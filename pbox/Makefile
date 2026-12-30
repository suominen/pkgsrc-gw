# $NetBSD$

DISTNAME=	pbox-0.1
CATEGORIES=	zz
MASTER_SITES=	${MASTER_SITE_GITHUB:=suominen/}
GITHUB_TAG=	v${PKGVERSION_NOREV}

MAINTAINER=	pkgsrc-maintainer@global-wire.fi
HOMEPAGE=	https://github.com/suominen/pbox
COMMENT=	Per-user chroot sandboxes for building pkgsrc packages
LICENSE=	2-clause-bsd

# Uses the chroot, null mounts, and release sets of NetBSD.
ONLY_FOR_PLATFORM=	NetBSD-*-*

DEPENDS+=	sudo-[0-9]*:../../security/sudo

NO_CONFIGURE=	yes

# The default of PBOX_GROUP, which the sudoers example names, too.
PKG_GROUPS=	pbox

PKG_SYSCONFSUBDIR=	pbox
EGDIR=			${PREFIX}/share/examples/pbox
CONF_FILES=		${EGDIR}/pbox.conf.example \
			${PKG_SYSCONFDIR}/pbox.conf

MAKE_FLAGS+=	PREFIX=${PREFIX}
MAKE_FLAGS+=	SYSCONFDIR=${PKG_SYSCONFDIR}
MAKE_FLAGS+=	EGDIR=${EGDIR}
MAKE_FLAGS+=	MANDIR=${PREFIX}/${PKGMANDIR}
MAKE_FLAGS+=	SUDO=${PREFIX}/bin/sudo

BUILD_DEFS+=	PKG_SYSCONFDIR

.include "../../mk/bsd.pkg.mk"
