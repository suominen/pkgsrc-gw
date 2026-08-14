# $NetBSD$

DISTNAME=	gw-base-3.14
CATEGORIES=	meta-pkgs
MASTER_SITES=	# empty

MAINTAINER=	pkgsrc-maintainer@global-wire.fi
COMMENT=	Basic system environment
LICENSE=	2-clause-bsd

# ESSENTIAL
DEPENDS+=	bash-completion>=2.8:../../shells/bash-completion
DEPENDS+=	bash>=5.0:../../shells/bash
DEPENDS+=	tcsh>=6.22:../../shells/tcsh
DEPENDS+=	zsh>=5.8:../../shells/zsh

DEPENDS+=	sudo>=1.9.17:../../security/sudo

DEPENDS+=	mosh>=1.3.2:../../net/mosh
DEPENDS+=	rrsync>=3.5.0:../../net/rrsync
DEPENDS+=	socat>=1.7.4.4:../../net/socat

DEPENDS+=	pkg_alternatives>=1.7:../../pkgtools/pkg_alternatives

DEPENDS+=	bat>=0.26.1:../../textproc/bat
DEPENDS+=	colorless>=107:../../misc/colorless
DEPENDS+=	csvkit>=0.9.0:../../textproc/csvkit
DEPENDS+=	fd-find>=10.4.2:../../sysutils/fd-find
DEPENDS+=	fq>=0.15.0:../../devel/fq
DEPENDS+=	fzf>=0.48.1:../../sysutils/fzf
DEPENDS+=	gron>=0.7.1:../../textproc/gron
DEPENDS+=	jq>=1.6:../../devel/jq
DEPENDS+=	par>=1.53:../../textproc/par
DEPENDS+=	ripgrep>=14.1.0:../../textproc/ripgrep
DEPENDS+=	sesh>=2.26.1:../../misc/sesh
DEPENDS+=	tmuxp>=1.67:../../misc/tmuxp
DEPENDS+=	yq>=2.14:../../textproc/yq
DEPENDS+=	zoxide>=0.9.9:../../sysutils/zoxide

DEPENDS+=	brotli>=1.1.0:../../archivers/brotli
DEPENDS+=	curl>=8.14.0:../../www/curl

# INFRASTRUCTURE
DEPENDS+=	ca-certificates>=20200601:../../security/ca-certificates
DEPENDS+=	mime-construct>=1.10:../../mail/mime-construct
DEPENDS+=	procmail>=3.22:../../mail/procmail

# BITTORRENT SERVER
#DEPENDS+=	transmission>=3.0:../../net/transmission

# DEVELOPMENT TOOLS
DEPENDS+=	git>=2.39.1:../../devel/git
DEPENDS+=	git-delta>=0.19.2:../../textproc/git-delta
DEPENDS+=	perl>=5.30:../../lang/perl5
DEPENDS+=	${PYPKGPREFIX}-pip>=20:../../devel/py-pip
DEPENDS+=	${PYPKGPREFIX}-pipx>=1.7.1:../../devel/py-pipx
DEPENDS+=	tig>=2.5.7:../../devel/tig

# UTILITIES
DEPENDS+=	${PYPKGPREFIX}-netaddr>=1.3.0:../../net/py-netaddr

# for GitHub
DEPENDS+=	gh>=2.3.0:../../net/gh

# CONVENIENCE TOOLS
DEPENDS+=	btop>=1.4.4:../../sysutils/btop
DEPENDS+=	htop>=2.2:../../sysutils/htop
DEPENDS+=	mtr>=0.93:../../net/mtr
DEPENDS+=	netname>=2.2:../../net/netname
DEPENDS+=	osname>=2.0:../../sysutils/osname
#DEPENDS+=	remind>=3.2:../../time/remind
#DEPENDS+=	tcptraceroute6>=1.0:../../net/tcptraceroute6
DEPENDS+=	watch>=3.2.6:../../misc/watch
DEPENDS+=	xfr>=0.9.4:../../net/xfr

# Mainly for py-postfix-mta-sts-resolver
DEPENDS+=	daemond>=1.0:../../sysutils/daemond

# Post Quantum Cryptography
DEPENDS+=	oqs-provider>=0.8:../../security/oqs-provider

# PACKAGE MANAGEMENT
DEPENDS+=	pkgin>=21.10.1:../../pkgtools/pkgin

# PACKAGE REPORTING
DEPENDS+=	depgraph>=20260312:../../pkgtools/depgraph

META_PACKAGE=	yes

.include "../../lang/python/pyversion.mk" # for PYPKGPREFIX
.include "../../mk/bsd.pkg.mk"
