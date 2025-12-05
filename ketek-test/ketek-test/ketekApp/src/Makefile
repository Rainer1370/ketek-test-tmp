TOP = ../..

include $(TOP)/configure/CONFIG

# ==============================================================
# Include and DBD search paths for external modules
# ==============================================================

USR_DBDFLAGS += -I$(ASYN)/dbd
USR_DBDFLAGS += -I$(ADCORE)/dbd
USR_DBDFLAGS += -I$(ADSUPPORT)/dbd
USR_DBDFLAGS += -I$(MCA)/dbd
USR_DBDFLAGS += -I$(BUSY)/dbd
USR_DBDFLAGS += -I$(CALC)/dbd
USR_DBDFLAGS += -I$(SSCAN)/dbd
USR_DBDFLAGS += -I$(KETEK)/dbd

USR_INCLUDES += -I$(ASYN)/include
USR_INCLUDES += -I$(ASYN)/include/os/Linux
USR_INCLUDES += -I$(ADCORE)/include
USR_INCLUDES += -I$(ADSUPPORT)/include
USR_INCLUDES += -I$(MCA)/include
USR_INCLUDES += -I$(BUSY)/include
USR_INCLUDES += -I$(CALC)/include
USR_INCLUDES += -I$(SSCAN)/include
USR_INCLUDES += -I$(KETEK)/include

# ==============================================================
# IOC product name
# ==============================================================

PROD_IOC = ketekApp

# ==============================================================
# Top-level DBD file (required)
# ==============================================================

DBD += ketekApp.dbd

# ==============================================================
# DBD component files
# ==============================================================

ketekApp_DBD += base.dbd
ketekApp_DBD += asyn.dbd
ketekApp_DBD += drvAsynIPPort.dbd
ketekApp_DBD += mcaSupport.dbd
ketekApp_DBD += busySupport.dbd
ketekApp_DBD += calcSupport.dbd
ketekApp_DBD += sscanSupport.dbd
ketekApp_DBD += ketekSupport.dbd

# ==============================================================
# Source files
# ==============================================================

# Auto-generated register file
ketekApp_SRCS += ketekApp_registerRecordDeviceDriver.cpp

# Main program
ketekApp_SRCS_DEFAULT += ketekAppMain.cpp

# Build the ketek driver as a reusable library
LIBRARY_IOC += ketek
ketek_SRCS   += ketek.cpp

# ==============================================================
# Libraries
# ==============================================================

DBD_NAME = ketekApp

ketekApp_LIBS += ketek
ketekApp_LIBS += mca
ketekApp_LIBS += ADBase
ketekApp_LIBS += asyn
ketekApp_LIBS += busy
ketekApp_LIBS += calc
ketekApp_LIBS += sscan

ifdef EPICS_QSRV_MAJOR_VERSION
  ketekApp_LIBS += qsrv
  ketekApp_LIBS += $(EPICS_BASE_PVA_CORE_LIBS)
  ketekApp_DBD  += PVAServerRegister.dbd
  ketekApp_DBD  += qsrv.dbd
endif

ketekApp_LIBS += $(EPICS_BASE_IOC_LIBS)

# Include common ADCore driver rules
include $(ADCORE)/ADApp/commonDriverMakefile

ketekApp_DBD += drvAsynIPPort.dbd

include $(TOP)/configure/RULES
