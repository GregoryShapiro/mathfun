# Math Fun - Educational Math Games

A collection of educational math games built with Flutter, designed with a child-friendly interface and engaging gameplay.

## Games

### Sum Master

A falling block puzzle game (Tetris-style) where children learn addition by creating rows or columns with a specific target sum.

#### Game Rules:
- Colorful number blocks fall from the top
- Move blocks left and right to position them
- Preview shows the next number block that will fall
- Create rows or columns where numbers sum to the target value
- When a row or column sums to the target value, it clears and blocks above fall down
- Chain reactions: After blocks fall, any new matches will clear automatically
- Earn points for each successful match
- Progress through levels with increasing difficulty
- Game over when blocks stack to the top

#### Controls:
- Left and right arrow keys to move blocks horizontally
- Down arrow key to accelerate falling
- Space key or Drop button to instantly drop the block to the bottom
- Touch controls for mobile devices (swipe left/right)
- On-screen control buttons

### Multiplication Master

A fun multiplication practice game where blocks with multiplication equations fall from the top, and players must position them in the correct column based on the ones digit of the answer.

#### Game Rules:
- Blocks display multiplication equations (e.g., "3×4")
- The bottom row shows numbered pipes (0-9)
- Drop blocks into the column matching the ones digit of the answer (e.g., 3×4=12, drop in column 2)
- Start with 5 hearts - lose one for each incorrect answer
- Earn points for each correct placement (higher levels = more points)
- Progress through 10 levels of increasing difficulty
- Levels 1-9: Practice specific multiplication tables (Level 1 = 1×n, Level 2 = 2×n, etc.)
- Level 10: Random multiplication problems
- Need 10 correct answers to advance to the next level
- Game over when you run out of hearts or blocks stack too high

#### Controls:
- Left and right arrow keys to move blocks horizontally
- Space key or Down arrow to instantly drop the block
- On-screen control buttons for touch devices

## Features

- **Two Educational Games**: Sum Master for addition practice and Multiplication Master for multiplication tables
- Kid-friendly visual design with vibrant colors, gradient effects, and rounded shapes
- Larger, more visually appealing blocks and equations for better visibility
- Preview of the next falling block
- Intuitive user interface with clear visual feedback and enhanced animations
- Progressive difficulty that adapts to the player's skill level
- Heart-based life system in Multiplication Master for forgiving gameplay
- Level-based progression (10 levels in Multiplication Master)
- Built with Flutter for cross-platform compatibility (Android, iOS, Web)
- Responsive design for various screen sizes
- **Multiple Languages Support**: Available in English, Russian, and Spanish
- Easy language switching with the language selector button
- Keyboard and touch controls for flexible input methods

## Running the Game

```bash
# Get dependencies
flutter pub get

# Run the app
flutter run
```

## Building for Different Platforms

```bash
# Android
flutter build apk

# Web
flutter build web
```

## Implementation Details

The game is built with:
- Flutter framework
- Material Design components with custom styling
- Google Fonts for child-friendly typography
- Stateful widgets for dynamic gameplay