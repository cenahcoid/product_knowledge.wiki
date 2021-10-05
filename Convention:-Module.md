# Module and Main Module

Please specify `main module` followed by `module`. Example of list main module and module:
- `ERP Master` (Main Module)
  - `Master Data` (Module)
  - `COA`
- `Perusahaan`
  - `Master Data`
  - `Departemen`
- ....

So the example for the module name should be `Perusahaan Master Data` and for the URL is `perusahaan/masterdata` or `perusahaan/master_data` and for module identfier should be `perusahaan_masterdata` or `perusahaan_master_data`.

## Sub Module

Each Module consist of sub module such as:

1. `Home` or `index` sub module contain page for listing data. Example of url `perusahaan/masterdata`.
2. `Baru` sub module contain page with form for creating new data. Example of url is `perusahaan/masterdata/baru`.
3. `Edit` sub module contain page with form for editing data. Example of url following with ID `perusahaan/masterdata/edit/12`.
4. `Detail` sub module contain page with detailed information for single data. Example of URL following with ID `perusahaan/masterdata/detail/12`.

Back to [Convention](https://github.com/cenahcoid/product_knowledge/wiki/Convention)