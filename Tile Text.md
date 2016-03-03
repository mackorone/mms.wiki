Tile text is yet another mechanism for conveying algorithm information to the user.
Here's the API for setting tile text:

```c++
// Sets the text of the tile at location (x, y) to the given text
void setTileText(int x, int y, const std::string& text);

// Clears the text of the tile at location (x, y), equivalnet to calling
// setTileText() and passing in the empty string
void clearTileText(int x, int y);

// Clears the text from all tiles in the maze, in a more efficient way than
// just calling clearTileText on all tiles
void clearAllTileText();
```

### Allowable Characters

Only certain characters can be used in tile text. They are as follows:

|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|   | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | / |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ? |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P | Q | R | S | T | U | V | W | X | Y | Z | [ | \ | ] | ^ | _ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| p | q | r | s | t | u | v | w | x | y | z | { | | | } | ~ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|



Any invalid characters, such as a newline or tab, will be replaced with




TODO:
- fonts
- alignment
- tile text implementation as images
- set tile text when distance declared
- text rows and cols
