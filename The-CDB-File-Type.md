<p align="center">
  <img src="http://castledb.org/img/icon_hd.png" title="CDB File Icon"><br>
<b>CDB Icon used by CastleDB</b>
</p>

## Recommended Software
> CastleDB (http://castledb.org/)

## What is it used for? (In Dead Cells)
> **CastleDB** is a light weight database written in **Haxe** with data composed of sheets.  It makes storing structured data extremely simple, much like working with an Excel spreadsheet and much simpler than a traditional database. The resulting data is stored in JSON making it easily used in almost any game engine or programming language. Most interestingly you can treat **2D game levels** just like any other data using the built-in level editor. - [GameFromScratch](http://www.gamefromscratch.com/post/2015/11/14/CastleDB-A-Game-Database-A-Level-Editor-Its-Both.aspx)

Currently, there is one file using this extension, which is `data.cdb`.

This file serves as a **configuration file** for most of the game's content, ranging from the pixels scale, to map tile chunks for the procedural generation.

PS: If you use CellPacker for unpacking, it will also create a data.exported.cdb file, which is not a file that's originally in the game, it's probably there just as a backup.

![CastleDB being used to edit map tile's properties.](https://lh3.googleusercontent.com/QRvYgGeuYLRIQTsmyU7-xxFJW-iPFvZhRrleYPwG8OXUGPEG3IfsA2tqvfmd4sSEho-_0DD-8MS8hPp9_bF1XR5rKyJl0aIKjlvz2qCXwbGoGbkuVdHRCpi6tqVD4sJgl5owNU1P)
> The image above shows CastleDB being used to edit map tile's properties. (Courtesy of [Gamasutra](https://www.gamasutra.com/blogs/SebastienBENARD/20170329/294642/Building_the_Level_Design_of_a_procedurally_generated_Metroidvania_a_hybrid_approach.php))

<br>

![CastleDB being used to create a map tile chunk.](https://lh6.googleusercontent.com/IdSBJXk7pOlujLkREmvF5ih_a0ujGo2rZnc5FFPkv0ZSrsX_dRyP_ZzQXatF6MJsmxwIa_gnSEZYhq5c0LxULAvne8ZYtgrALpHtdckNrvH2ZhVjT58xEuXc_FnoEUu32AT33jd9)
> **CastleDB** can also be used to create **level tile chunks** using it's built-in tilemap editor. (Courtesy of [Gamasutra](https://www.gamasutra.com/blogs/SebastienBENARD/20170329/294642/Building_the_Level_Design_of_a_procedurally_generated_Metroidvania_a_hybrid_approach.php))

## Altering the file
CDB files can be edited with **CastleDB** or edited directly as JSON.