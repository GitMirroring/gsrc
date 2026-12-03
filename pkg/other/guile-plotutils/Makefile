# Copyright ©2020 Carl Hansen <carlhansen@gnu.org>
#
# This file is part of GSRC, the GNU Source Release Collection.
# http://www.gnu.org/software/gsrc
#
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

NAME =    guile_plotutils
GARNAME = guile_plotutils
GARVERSION =  1.1.1
HOME_URL = https://github.com/spk121/guile-plotutils
DESCRIPTION = guile scheme  wrapper to gnu plotutils
define BLURB
endef

######################################################################
# https://github.com/spk121/guile-plotutils/releases/download/v1.1.1/guile_plotutils-1.1.1.tar.gz
MASTER_SITES = $(MASTER_GITHUB)
MASTER_SUBDIR =  spk121/$(GARNAME)/releases/download/v$(GARVERSION)/
DISTFILES = guile_plotutils-$(GARVERSION).tar.gz
SIGFILES  = $(DISTFILES).sha256

BUILDDEPS =
LIBDEPS =

######################################################################

include ../../../gar/gar.lib/autotools.mk
include ../../../gar/gar.lib/info.mk
include config.mk

