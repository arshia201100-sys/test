ARCHS = arm64 arm64e
TARGET = iphone:clang:latest:14.0

include $(THEOS)/makefiles/common.mk

LIBRARY_NAME = CloudUnlocker
CloudUnlocker_FILES = Tweak.xm
CloudUnlocker_CFLAGS = -fobjc-arc
CloudUnlocker_INSTALL_PATH = /usr/lib

include $(THEOS_MAKE_PATH)/library.mk
