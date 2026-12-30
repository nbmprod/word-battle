# Word Battle

Sea battle with hidden words, for two players. Runs in the phone browser, on one phone or two.

## Put it online with GitHub Pages

1. Create a new public repository, for example `word-battle`.
2. Choose "uploading an existing file" and add all the files from this folder (the files, not the folder itself). Commit.
3. Open Settings > Pages. Under "Branch" choose `main` and `/ (root)`, then Save.
4. After a minute or two the game is at `https://YOUR-NAME.github.io/word-battle/`.

## How two phones connect

The first player's phone runs the game and holds both grids. The second player opens the invite link.
Moves go directly between the phones over WebRTC. The free public PeerJS service helps the phones find each other.

Word lists, font and libraries: see `credits.txt`.
