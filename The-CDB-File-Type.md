<p align="center">
  <img src="http://castledb.org/img/icon_hd.png" title="CDB File Icon"><br>
<b>CDB Icon used by CastleDB</b>
</p>

## Recommended Software
> CastleDB (http://castledb.org/)

## What is it used for? (In Dead Cells)
> **CastleDB** is a light weight database written in **Haxe** with data composed of sheets.  It makes storing structured data extremely simple, much like working with an Excel spreadsheet and much simpler than a traditional database. The resulting data is stored in JSON making it easily used in almost any game engine or programming language. Most interestingly you can treat **2D game levels** just like any other data using the built-in level editor. - [GameFromScratch](http://www.gamefromscratch.com/post/2015/11/14/CastleDB-A-Game-Database-A-Level-Editor-Its-Both.aspx)

Currently, there are two files using this extension, which are `data.cdb` and `data.exported.cdb`.

These files serve as **configuration files** for most of the game's content, ranging from item creation to map tile chunks for the procedural generation. *(**Required extra info**: What's the difference between each of the files? Do both of them need to be edited for changes to be applied?)*

![CastleDB being used to edit map tile's properties.](https://lh3.googleusercontent.com/QRvYgGeuYLRIQTsmyU7-xxFJW-iPFvZhRrleYPwG8OXUGPEG3IfsA2tqvfmd4sSEho-_0DD-8MS8hPp9_bF1XR5rKyJl0aIKjlvz2qCXwbGoGbkuVdHRCpi6tqVD4sJgl5owNU1P)
> The image above shows CastleDB being used to edit map tile's properties. (Courtesy of [Gamasutra](https://www.gamasutra.com/blogs/SebastienBENARD/20170329/294642/Building_the_Level_Design_of_a_procedurally_generated_Metroidvania_a_hybrid_approach.php))

<br>

![CastleDB being used to create a map tile chunk.](https://lh6.googleusercontent.com/IdSBJXk7pOlujLkREmvF5ih_a0ujGo2rZnc5FFPkv0ZSrsX_dRyP_ZzQXatF6MJsmxwIa_gnSEZYhq5c0LxULAvne8ZYtgrALpHtdckNrvH2ZhVjT58xEuXc_FnoEUu32AT33jd9)
> **CastleDB** can also be used to create **level tile chunks** using it's built-in tilemap editor. (Courtesy of [Gamasutra](https://www.gamasutra.com/blogs/SebastienBENARD/20170329/294642/Building_the_Level_Design_of_a_procedurally_generated_Metroidvania_a_hybrid_approach.php))

## Altering the file
CDB files can be edited with **CastleDB** or edited directly as JSON.