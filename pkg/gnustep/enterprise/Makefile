# Copyright © 2013, 2014 Brandon Invergo <brandon@invergo.net>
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

NAME = EnterpriseControlConfigurationLogging
GARNAME = enterprise
UPSTREAMNAME = EnterpriseControlConfigurationLogging
GARVERSION = 1.1.3
HOME_URL = http://www.gnustep.org/
DESCRIPTION =  	Classes for building and administering 24*7 server \
processes for large scale software systems.

######################################################################

MASTER_SITES = $(MASTER_GNUSTEP)/
MASTER_SUBDIR = libs/
DISTFILES = $(DISTNAME).tar.gz
SIGFILES = $(DISTNAME).tar.gz.sig

BUILDDEPS = gnustep-libs-base
#net-snmp
LIBDEPS =

WORKOBJ = $(WORKSRC)

######################################################################

include ../../../gar/gar.lib/gnustep.mk
include config.mk
