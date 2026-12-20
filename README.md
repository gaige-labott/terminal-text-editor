# Terminal Text Editor

A terminal based text editor written in C.  I started this project by following the Kilo text editor tutorial to learn more about C, memory management, and how text editors work.  After completing the turtorial, I continued working on the editor by adding several features of my own.

## Screenshot

![Terminal Text Editor] (screenshot.png)

## Features

- Opening, editing, and saving files
- Syntax highlighting for C and C++
- Interactive text search
- Horizontal and vertical scrolling
- Cursor navigation

## Features I Added

- **Line numbers:** Displays the line number next to each line of text.
- **Soft tabs:** Inserts four spaces instead of a tab character.
- **Smart backspace:** Removes four consecutive spaces at once when possible.
- **Automatic indentation:** Carries indentation over from the previous line when pressing Enter.
- **Text selection:** Allows users to select text across multiple lines using the keyboard.
- **Copy and paste:** Allows users to copy selected text and paste it elsewhere in the editor using an internal clipboard.

## Requirements 

- GCC 
- GNU Make
- Linux or WSL

To compile the project, run:
`make`

## Running the Editor 

To open an empty file, run:
`./textEditor`

To open an existing file, run:
`./textEditor filename.txt`

## Keyboard Shortcuts 

| Shortcut    | Action                           |
|-------------|----------------------------------|
| CTRL-S      | Save                             |
| CTRL-Q      | Quit                             |
| CTRL-F      | Find Text                        |
| CTRL-B      | Toggle selection                 |
| CTRL-C      | Copy selected text               |
| CTRL-V      | Paste copied text                |
| ESC         | Cancel selection                 |
| Tab         | Insert four spaces               |
| Arrow Keys  | Move cursor or extend selection  |

## License

This project is based on the Kilo text editor, originally written by Salvatore Sanfilippo and released under the BSD 2-Clause license.  See the LICENSE file for details.   
