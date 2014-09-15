## Data Formats

### Files and Chunks
* [TBB1](Formats/TBB1) files (.tbb, .mbb): Data table files, used for various binary data and messages.
 * [TBL1](Formats/TBL1) chunks: Binary data tables, contained within TBB1 files. See below for documentation about specific tables.
 * [MTBL](Formats/MTBL) chunks: Message tables, contained within TBB1 files.
* [FBIN](Formats/FBIN) files (.bin): Archive files, most of the time containing several LZ77-compressed TBB1 files.

### Data Tables
* [Item.tbb / Equipment](Formats/Tables/EquipItems): Equipment data table, defining weapons, armor, etc.
* [Item.tbb / Misc. Items](Formats/Tables/MiscItems): General item data table, defining medicine, etc.
* [ItemCompound.tbb](Formats/Tables/ItemCompounds): Data table defining item availability requirements.
* ...

### Character Maps
* [EU/US Character Map](Formats/CharacterMaps/EUUS): Character map for the European and American version.
* [JP Character Map](Formats/CharacterMaps/JP): Character map for the Japanese version.
