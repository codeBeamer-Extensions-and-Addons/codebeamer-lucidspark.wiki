# Migrate codebeamer-cards from Miro

If you have been using [codebeamer-cards for miro](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-miro) before and would like to migrate a board full of cards to Lucid, read on to find out how to do that.  

_Mind that the inverse (migrate from Lucid to Miro) is not currently supported._

## Export from Miro

On a Miro board, with [codebeamer-cards for miro](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-miro) installed, open the import modal, go to the Settings, and navigate to the tab `Lucid Export`.  
Clicking the `Export` button there will generate a `miro-export-{date}.json` file, which contains the ids of the codebeamer items on the board along with their respective coordinates.

![miro_export](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-lucidspark/assets/70019423/68a2ae25-48cc-4186-bf73-310878697d32)

## Import to Lucid

On a Lucidspark board with _codebeamer-cards for lucid_ installed, open the import modal, go to the Settings, and navigate to the tab `Miro Import`.  
Upload the previously exported `JSON` file, then click on `Import`. This will fetch the respective codebeamer items' data and generate cards for them on the Lucid board at the same location that they were on your Miro board.

![lucid_import](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-lucidspark/assets/70019423/ed6e35a0-ed91-4542-8110-04cf5072049d)

_Mind that the coordinates are absolute. If you have other elements on the board, they might not line up exactly the way you wanted._

## Sample

See here an example, where on the left is a Miro board which was migrated to a Lucidspark board with the above described process.

![image](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-lucidspark/assets/70019423/52ef2a8f-0397-40af-9247-aad6edb92c93)

