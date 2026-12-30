# $NetBSD$

DISTNAME=	gw-dev-2.9
CATEGORIES=	meta-pkgs
MASTER_SITES=	# empty

MAINTAINER=	pkgsrc-maintainer@global-wire.fi
COMMENT=	Development environment tools
LICENSE=	2-clause-bsd

DEPENDS+=	gw-base>=2.0:../../zz/gw-base

# DEVELOPMENT TOOLS
DEPENDS+=	ast-grep>=0.41.1:../../devel/ast-grep
DEPENDS+=	autoconf>=2.71:../../devel/autoconf
DEPENDS+=	automake>=1.16:../../devel/automake
DEPENDS+=	difftastic>=0.67.0:../../devel/difftastic
DEPENDS+=	digest>=20190127:../../pkgtools/digest
DEPENDS+=	gettext-m4>=0.21:../../devel/gettext-m4
DEPENDS+=	libkver>=0.7.2:../../pkgtools/libkver
DEPENDS+=	lintpkgsrc>=4.96:../../pkgtools/lintpkgsrc
DEPENDS+=	pbox>=0.1:../../zz/pbox
DEPENDS+=	pkgdiff>=1.9:../../pkgtools/pkgdiff
DEPENDS+=	pkglint>=20.3.1:../../pkgtools/pkglint
#DEPENDS+=	${PYPKGPREFIX}-pipenv>=2023.9.1:../../devel/py-pipenv
DEPENDS+=	revbump>=2.15:../../pkgtools/revbump
DEPENDS+=	sandboxctl>=1.1:../../sysutils/sandboxctl
DEPENDS+=	unidiff>=1.0:../../devel/unidiff

# MERCURIAL
DEPENDS+=	mercurial>=6.9.4:../../devel/mercurial
DEPENDS+=	${PYPKGPREFIX}-hg-evolve>=11.1.8:../../devel/py-hg-evolve

CONFLICTS+=	gnupg2-as-gpg-1.*
DEPENDS+=	gnupg2>=2.5.17:../../security/gnupg2

# PACKAGING TOOLS
#
# - We only want these in the sandboxes, really, to avoid
#   accidental package churn on the actual systems.
# - On the installed OS we would want to use pkgin instead.
#
#DEPENDS+=	pkg_chk>=2.0:../../pkgtools/pkg_chk
#DEPENDS+=	pkg_rolling-replace>=0.24.12:../../pkgtools/pkg_rolling-replace

# REPOSITORY TOOLS
# reposurgeon or cvs-fast-export needs coreutils for some command...
# coreutils
# cvs-fast-export
# reposurgeon
#
# rcs-fast-export needs ruby

META_PACKAGE=	yes

.include "../../lang/python/pyversion.mk" # for PYPKGPREFIX
.include "../../mk/bsd.pkg.mk"
