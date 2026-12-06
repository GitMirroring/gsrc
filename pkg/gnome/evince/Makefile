# Copyright © 2016-2022,2025-2026  Carl Hansen <carlhansen@gnu.org>
#
# This file is part of GSRC, the GNU Source Release Collection.
# http://www.gnu.org/software/gsrc
#
# GSRC is free software: you can redistribute it and/or modify it
# under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# GSRC is distributed in the hope that it will be useful, but WITHOUT
# ANY WARRANTY; without even the implied warranty of MERCHANTABILITY
# or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public
# License for more details.
#
# You should have received a copy of the GNU General Public License
# along with GSRC.  If not, see <http://www.gnu.org/licenses/>.
#
# Send bug reports and comments about GSRC problems to bug-gsrc@gnu.org

NAME =    evince
GARNAME = evince
GARVERSION = 49.alpha.2
# 48.4
HOME_URL = https://wiki.gnome.org/Apps/Evince
DESCRIPTION = View multipage documents, ps pdf dvi djvu etc
define BLURB
View multipage documents. File types it can display include
PDF, Postscript, djvu, tiff, dvi, XPS, SyncTex support with gedit,
comics books (cbr, cbz, cb7 and cbt), and more.
endef

######################################################################

empty:=
space:= $(empty) $(empty)
VERSION_LIST = $(subst .,$(space),$(GARVERSION))
SERIES = $(subst $(space),.,$(wordlist 1,1,$(VERSION_LIST)))

MASTER_SITES = $(MASTER_GNOME)
MASTER_SUBDIR = $(GARNAME)/$(SERIES)/
DISTFILES = $(DISTNAME).tar.xz  $(DISTNAME).sha256sum
SIGFILES =

# apt install libpoppler-glib-dev libpoppler-glib-doc  libnautilus-extension-dev
BUILDDEPS =
LIBDEPS =
#PATCHFILES = evince.49.alpha.1.patch


######################################################################

include ../../../gar/gar.lib/mesonninja.mk
include config.mk

