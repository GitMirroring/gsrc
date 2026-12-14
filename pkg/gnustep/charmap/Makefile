# Copyright © 2026 Carl Hansen <carlhansen@gnu.org>
#
# This file is part of GSRC.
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
#
# Send bug reports and comments about GSRC problems to bug-gsrc@gnu.org

NAME = charmap
GARNAME = charmap
GARVERSION = 0.3rc1
HOME_URL =  https://gnustep.org
DESCRIPTION = character map
define BLURB
endef

######################################################################
#https://download.savannah.gnu.org/releases/charmap/charmap-0.3rc1.tar.gz
MASTER_SITES = $(MASTER_SAVANNAH_RELEASES)
MASTER_SUBDIR =  $(GARNAME)/
DISTFILES = $(DISTNAME).tar.gz
SIGFILES =
CONFIGURE_SCRIPTS =

BUILDDEPS =  gnustep-libs-back
LIBDEPS =
WORKSRC = $(WORKDIR)/charmap-0.3
WORKOBJ = $(WORKSRC)
PATCHFILES = ftbfs-fix.patch gcc-warnings.patch fix-exception-gui0.24.patch
PATCHOPTS = -p1


######################################################################

include ../../../gar/gar.lib/gnustep.mk
include config.mk
