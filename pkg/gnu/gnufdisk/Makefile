# Copyright © 2013 Brandon Invergo <brandon@invergo.net>
# Copyright © 2022 Carl Hansen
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

# Send bug reports and comments about GSRC problems to bug-gsrc@gnu.org

NAME = GNUfdisk
GARNAME = gnufdisk
GARVERSION = 2.0.0a1
HOME_URL = http://www.gnu.org/software/fdisk/
DESCRIPTION = Low-level disk partitioning and formatting
define BLURB
GNU fdisk provides a GNU version of the common disk partitioning tool
fdisk.  fdisk is used for the creation and manipulation of disk
partition tables, and it understands a variety of different formats.
endef

######################################################################

MASTER_SITES = $(MASTER_GNU)
MASTER_SUBDIR = fdisk/
DISTFILES = $(DISTNAME).tar.gz
SIGFILES = $(DISTNAME).tar.gz.sig
PATCHFILES = $(DISTNAME)-add-info-dir-entry.diff

BUILDDEPS = guile
# gettext libtool ncurses e2fsprogs parted
LIBDEPS =
######################################################################
include ../../../gar/gar.lib/autotools.mk
include ../../../gar/gar.lib/info.mk
include config.mk

#CONFIGURE_ARGS = "-I$(WORKSRC)/common"
# not good enough; FIXME
BUILD_ARGS = CFLAGS="--std=c99 -I$(WORKSRC)/common/include"


