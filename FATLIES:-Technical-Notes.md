# Technical Notes
Here are some technical notes for FATLIES.

## Error Messages
Here are lists of error messages that sometimes occurred while using the system.

### **Error:** Proses tambah data tidak bisa dilakukan, coba beberapa saat lagi
This error raised when Asynchronous Java Script (AJAX) Request failed while doing insert (tambah), update (edit), or delete (hapus) data.

#### Solution 1
If there is no code update to system for a while, it might caused by timeout session. So it can be done by logout and login to system and try the same process again.

#### Solution 2
Create an issue on related github project and describe the step by step process to reproduce the error.

