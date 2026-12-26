# FFXI Inventory

See and organize your Final Fantasy XI bags from a page in your browser. For Windower 4 on Windows.

## [Download FFXI Inventory](https://github.com/maikumagii/ffxi-inventory-releases/releases/latest/download/ffxi-inventory.zip)

Nothing else to install. About 39 MB.

1. Right-click the downloaded zip, choose **Properties**, tick **Unblock** if it is there, and press OK.
2. Unzip it and put the `bagsync` folder into `Windower4\addons`.
3. The first time, before you start the game: double-click `start.bat` in that folder. If Windows asks something, allow it
   (for the firewall, private networks only). A page opens in your browser. Leave the black window open.
4. In game, type `//lua load bagsync`. From then on the addon starts everything by itself.

To update, close the FFXI Inventory window, replace the `bagsync` folder's files with the new ones, double-click `start.bat`
once, and type `//lua reload bagsync`. `README.txt` in the folder explains everything else.

It never drops, sells or uses your items. Like any third-party addon, it is against Square Enix's terms.
This is an early version: try it with a few cheap items first.

<details>
<summary>Other downloads</summary>

- [Small version](https://github.com/maikumagii/ffxi-inventory-releases/releases/latest/download/ffxi-inventory-small.zip),
  for PCs that already have Node.js 22.2 or newer
- [Source code](https://github.com/maikumagii/ffxi-inventory-releases/releases/latest/download/ffxi-inventory-source.zip),
  under the [GNU GPL v3](LICENSE). "Source code" under a release's Assets is only this page; use this link instead.

</details>
