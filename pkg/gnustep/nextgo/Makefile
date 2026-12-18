# Copyright ©2017 Carl Hansen <carlhansen@gnu.org>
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

NAME = NeXTGo
GARNAME = nextgo
UPSTREAMNAME = NeXTGo
GARVERSION = 3.0
HOME_URL = http://www.non-gnu.org/gap/nextgo/
DESCRIPTION = A GNUstep go game
define BLURB
endef

######################################################################
# http://savannah.nongnu.org/download/gap/NeXTGo-3.0.tar.gz
# https://download.savannah.gnu.org/releases/gap/NeXTGo-3.0.tar.gz
MASTER_SITES = https://download.savannah.gnu.org/
MASTER_SUBDIR = releases/gap/
DISTFILES = $(DISTNAME).tar.gz
SIGFILES =  $(DISTNAME).tar.gz.sig

BUILDDEPS =
LIBDEPS =
CONFIGURE_SCRIPTS =
WORKOBJ = $(WORKSRC)
######################################################################

include ../../../gar/gar.lib/gnustep.mk
include config.mk

# BUILD_ARGS = GNUSTEP_SYSTEM_ROOT=$(prefix)


