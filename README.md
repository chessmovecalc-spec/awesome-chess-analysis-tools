# awesome-chess-analysis-tools

A short, hand-picked list of free tools, libraries and references for analysing chess games and positions. Everything here is free to use; open-source projects are marked with their licence family where it matters. Suggestions are welcome through pull requests (see [CONTRIBUTING](CONTRIBUTING.md)).

**Fair play note:** engines are for studying finished games, puzzles and your own training. Do not use them during live rated games.

## Contents

- [Online analysis boards](#online-analysis-boards)
- [Engines](#engines)
- [Python libraries](#python-libraries)
- [JavaScript and web libraries](#javascript-and-web-libraries)
- [Other languages](#other-languages)
- [Game databases and opening data](#game-databases-and-opening-data)
- [Position and notation tools](#position-and-notation-tools)
- [Desktop software](#desktop-software)
- [Learning and training](#learning-and-training)
- [Reference](#reference)

## Online analysis boards

- [Lichess analysis board](https://lichess.org/analysis) - free cloud and in-browser Stockfish analysis, opening explorer and endgame tablebases.
- [Lichess board editor](https://lichess.org/editor) - set up any position and export the FEN.
- [Lichess studies](https://lichess.org/study) - shared, annotated analysis boards you can collaborate on.
- [Chess.com analysis board](https://www.chess.com/analysis) - free board for loading PGN or FEN with engine lines.
- [Syzygy tablebase lookup](https://syzygy-tables.info/) - perfect endgame results for positions with up to seven pieces.
- [ChessMoveCalc](https://chessmovecalc.com/) - free browser tools: Stockfish move calculator, Elo rating calculator and algebraic notation converter, no sign-up.

## Engines

- [Stockfish](https://stockfishchess.org/) - the leading open-source engine (GPL).
- [Stockfish source code](https://github.com/official-stockfish/Stockfish) - read how it works, build it yourself.
- [Fishtest](https://tests.stockfishchess.org/) - the distributed testing framework that tunes Stockfish; you can donate CPU time.
- [Fishtest repository](https://github.com/official-stockfish/fishtest)
- [stockfish.wasm (Lichess)](https://github.com/lichess-org/stockfish.wasm) - Stockfish compiled to WebAssembly for in-browser use.
- [Chess Programming Wiki](https://www.chessprogramming.org/) - the encyclopedia of engine development: search, evaluation, bitboards.
- [Perft](https://www.chessprogramming.org/Perft) - the standard move-generator correctness test with known node counts.

## Python libraries

- [python-chess](https://github.com/niklasf/python-chess) - move generation, PGN and FEN parsing, UCI engine communication, tablebase probing.
- [python-chess documentation](https://python-chess.readthedocs.io/) - full API docs with examples.
- [berserk](https://github.com/lichess-org/berserk) - official Python client for the Lichess API.
- [PyChess](https://github.com/pychess/pychess) - desktop chess client written in Python ([project site](https://pychess.github.io/)).

## JavaScript and web libraries

- [chess.js](https://github.com/jhlywa/chess.js) - move generation, validation, FEN and PGN handling.
- [chessboard.js](https://chessboardjs.com/) - a simple JavaScript chessboard widget ([repository](https://github.com/oakmac/chessboardjs)).
- [Chessground](https://github.com/ornicar/chessground) - the board UI that powers Lichess.
- [cm-chessboard](https://github.com/shaack/cm-chessboard) - lightweight ES module board with SVG pieces.
- [pgn-viewer](https://github.com/mliebelt/pgn-viewer) - embed PGN games with a move list on a web page.

## Other languages

- [shakmaty](https://github.com/niklasf/shakmaty) - Rust chess and variant move generation.
- [scalachess](https://github.com/lichess-org/scalachess) - the Scala rules library behind Lichess.
- [chess-library](https://github.com/Disservin/chess-library) - fast header-only C++ move generation and PGN parsing.
- [libchess](https://github.com/kz04px/libchess) - C++ chess library with FEN, PGN and perft support.

## Game databases and opening data

- [Lichess open database](https://database.lichess.org/) - billions of rated games released monthly under CC0.
- [Lichess chess-openings](https://github.com/lichess-org/chess-openings) - ECO opening names with PGN and FEN in TSV files.
- [Lichess opening explorer](https://github.com/lichess-org/lila-openingexplorer) - source of the opening statistics service.
- [PGN Mentor](https://www.pgnmentor.com/files.html) - downloadable PGN collections by player, event and opening.
- [Lichess API documentation](https://lichess.org/api) - free API for games, puzzles, tablebases and more.

## Position and notation tools

- [Wikipedia: FEN](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation) - the six fields explained with examples.
- [Wikipedia: PGN](https://en.wikipedia.org/wiki/Portable_Game_Notation) - the standard game-record format.
- [Chess.com: chess notation](https://www.chess.com/terms/chess-notation) - a beginner overview of algebraic notation.
- [ChessVision.ai](https://www.chessvision.ai/) - recognise a position from a screenshot or photo and export a FEN.

## Desktop software

- [Cute Chess](https://www.cutechess.com/) - GUI and command-line tool for running engine matches ([source](https://github.com/cutechess/cutechess)).

## Learning and training

- [Lichess puzzles](https://lichess.org/training) - free tactics trainer with themes and rated puzzles.
- [Lichess practice](https://lichess.org/practice) - guided drills for checkmates, endgames and strategy.
- [Chess.com lessons](https://www.chess.com/lessons) - structured lessons (some require a paid plan).
- [8th Rank](https://8thrank.app/) - free, open-source trainer for Windows, macOS, Linux and Android: lessons, offline puzzles, games against Stockfish with mistakes explained in plain words, and live classes for teachers ([source](https://github.com/Abhiraj-Tulsyan/eighth-rank)).

## Reference

- [FIDE rating regulations](https://handbook.fide.com/chapter/B02RatingRegulationsEffective20240101) - the official K-factor and rating rules.
- [FIDE ratings](https://ratings.fide.com/) - official rating lists and player profiles.
- [Wikipedia: Elo rating system](https://en.wikipedia.org/wiki/Elo_rating_system) - the maths behind rating changes.

## Contributing

Please read [CONTRIBUTING](CONTRIBUTING.md) first. Only free, actively useful resources, one line each, alphabetical within a section where practical.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright to this list.
