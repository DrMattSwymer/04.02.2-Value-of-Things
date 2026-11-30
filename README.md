# Guess the Value

A self-contained, scale-ready classroom game for estimating the value of everyday and collectible items.

## Run

Open `index.html` in a modern browser. No build step or external JavaScript library is required.

The app supports team scoring, a configurable item bank, item/source validation, optional image checks, audience display, and JSON/CSV import and export.

## Use the supplied item bank

The companion bank is `data/item-bank.json` (206 items). In the game, open **Item Manager → Import JSON** and select that file. Importing replaces the item bank currently saved in this browser; the imported bank is then kept in local storage.

## Data and privacy

Game settings, scores, and item-bank edits are saved in the browser's local storage. The page does not send game data to a server. Images use URLs in the item bank; displaying images or choosing **Check Images** may contact those image hosts. CSV and JSON exports are downloaded locally.

Do not store confidential information in team names or item notes. Review exported files before sharing or committing custom item-bank data.

## Classroom use

Item values and source details can change over time. Review the item's source and verification date before using it as a current price. Treat values as estimates for the activity, not financial advice.

No license has been specified for this project.
