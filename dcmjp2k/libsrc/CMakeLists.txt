# declare additional include directories
include_directories("${dcmjp2k_SOURCE_DIR}/include" "${ofstd_SOURCE_DIR}/include" "${oflog_SOURCE_DIR}/include" "${dcmdata_SOURCE_DIR}/include" "${dcmimgle_SOURCE_DIR}/include" "${dcmimage_SOURCE_DIR}/include" ${ZLIB_INCDIR})

# create library from source files
DCMTK_ADD_LIBRARY(dcmjp2k
  djcparam.cc
  djdecode.cc
  djencode.cc
  djrparam.cc
  djcodecd.cc
  djutils.cc
  djcodece.cc
)

DCMTK_TARGET_LINK_MODULES(dcmjp2k ofstd oflog dcmdata dcmimgle dcmimage openjp2)
