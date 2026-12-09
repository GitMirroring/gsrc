# Copyright © 2019,2024,2026 Carl Hansen <carlhansen@gnu.org>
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

NAME = log4cpp
GARNAME = log4cpp
GARVERSION = 1.1.6
HOME_URL =	https://sourceforge.net/projects/log4cpp/
DESCRIPTION = logging tools and library for C++
define BLURB
Log4cpp is library of C++ classes for flexible logging to files,
syslog, IDSA and other destinations. It is modeled after the
Log4j (http://jakarta.apache.org/log4j) Java library, staying as close
to their API as is reasonable.
endef

######################################################################
#https://sourceforge.net/projects/log4cpp/files/log4cpp-1.1.x%20%28new%29/log4cpp-1.1/log4cpp-1.1.3.tar.gz/download
#https://sourceforge.net/projects/log4cpp/files/REL_1.1.6_Mar_12_2026/log4cpp-1.1.6.tar.gz/download

#MASTER_SITES =  https://downloads.sourceforge.net/
#MASTER_SUBDIR = sourceforge/$(GARNAME)/
MASTER_SITES = https://sourceforge.net/
MASTER_SUBDIR =  projects/log4cpp/files/REL_1.1.6_Mar_12_2026/
DISTFILES = $(DISTNAME).tar.gz

SIGFILES =

BUILDDEPS =
LIBDEPS =

WORKSRC = $(WORKDIR)/$(GARNAME)
######################################################################

include ../../../gar/gar.lib/autotools.mk
include config.mk

CONFIGURE_ARGS = --prefix=$(prefix)  DESTDIR=$(packageDESTDIR)


pre-install:
	mkdir -p $(packageprefix)
	ls -lRa $(packageprefix)
	$(INSTALL_DOCS)  $(WORKOBJ)/doc/html/*
	$(INSTALL_MAN)  $(WORKOBJ)/doc/man/man3/*

