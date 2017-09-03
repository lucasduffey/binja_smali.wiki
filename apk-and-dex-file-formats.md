http://android-developers.blogspot.com/2016/11/understanding-apk-packaging-in-android-studio-2-2.html

TODO
* need headers listed here

# APK file format
* aka ZIP (https://github.com/corkami/pics/blob/master/binary/ZIP.png)
* 010 editor template: https://www.sweetscape.com/010editor/repository/files/ZIP.bt (ZIPFILERECORD is first struct)
* TODO: need headers listed here 
  * ./external/zlib/src/contrib/minizip/unzip.h - might be relevant for android
```
struct {
  char file_signature[4];
  uint16_t version;
  uint16_t flags;
  uint16_t compression_method;
  uint16_t file_time;
  uint16_t file_date;
  char crc_32[4];
  uint32_t compressed_size;
  uint32_t uncompressed_size;
} zip_file_record
```

# APK Signature Scheme v2
* https://source.android.com/security/apksigning/v2.html
* new signatures take significantly less time to verify (faster install)
* enhanced security and extensibility of this new signing format (need details)
* new tool called "apksigner"

# Dex
* https://github.com/corkami/pics/blob/master/binary/DalvikEXecutable.pdf
* TODO: find it