# Technical Tasks - 2D Platformer Video Game

## Phase 1: Initial Setup and Base Structure

### T1.1: Create basic HTML structure
- [ ] Create `index.html` file with basic HTML5 structure
- [ ] Add `<head>` tags with UTF-8 meta charset and game title
- [ ] Create main game container in `<body>`
- [ ] Add `<style>` section for inline CSS
- [ ] Add `<script>` section for inline JavaScript

### T1.2: Configure game area (Canvas/Container)
- [ ] Create game container element (div or canvas)
- [ ] Define game area dimensions (minimum 800x600px)
- [ ] Apply CSS styles to center and position the game area
- [ ] Configure overflow and relative/absolute positioning

### T1.3: Establish global variable system
- [ ] Define variables for game state (gameState, score, lives, etc.)
- [ ] Create game configuration object (speeds, sizes, colors)
- [ ] Initialize physics variables (gravity, jump speed, etc.)
- [ ] Define constants for game states (START, PLAYING, GAME_OVER, VICTORY)

---

## Phase 2: Rendering System and Game Loop

### T2.1: Implement main game loop
- [ ] Create `gameLoop()` function using `requestAnimationFrame` or `setInterval`
- [ ] Implement FPS control (target 60 FPS)
- [ ] Add canvas/game area cleanup function
- [ ] Integrate delta time for FPS-independent movement

### T2.2: Create rendering system
- [ ] Implement `clearCanvas()` function to clear the game area
- [ ] Create `render()` function that draws all game elements
- [ ] Implement background rendering
- [ ] Add function to draw game elements (character, platforms, enemies, etc.)

### T2.3: Implement coordinate and positioning system
- [ ] Define 2D coordinate system (x, y)
- [ ] Create helper functions to convert coordinates to pixels
- [ ] Implement layer system (background, platforms, obstacles, enemies, character, UI)

---

## Phase 3: Character and Controls

### T3.1: Create character object
- [ ] Define `character` object with properties (x, y, width, height, velocityX, velocityY)
- [ ] Implement character state (onGround, isJumping, facing)
- [ ] Create `createCharacter()` function to initialize the character
- [ ] Define initial character position

### T3.2: Implement input system
- [ ] Create object to track pressed keys (keys = {})
- [ ] Implement event listeners for `keydown` and `keyup`
- [ ] Map keys: Arrow Left/Right, WASD for horizontal movement
- [ ] Map keys: Spacebar, Arrow Up for jumping
- [ ] Implement detection of multiple simultaneous keys

### T3.3: Implement character horizontal movement
- [ ] Create `handleCharacterMovement()` function
- [ ] Implement left/right movement with acceleration/deceleration
- [ ] Add maximum velocity limits
- [ ] Implement friction when there's no input
- [ ] Ensure character doesn't leave game area boundaries

### T3.4: Implement jump and physics system
- [ ] Create `handleJump()` function to initiate jump
- [ ] Implement ground detection (isOnGround)
- [ ] Apply constant gravity to character
- [ ] Implement initial jump velocity
- [ ] Prevent double jump (only jump when on ground)
- [ ] Add jump height limit

### T3.5: Render character
- [ ] Create `drawCharacter()` function to draw the character
- [ ] Implement visual representation of character (rectangle, circle, or simple sprite)
- [ ] Add direction animation (looking left/right)
- [ ] Apply CSS styles or draw with JavaScript

---

## Phase 4: Platform System

### T4.1: Define platform structure
- [ ] Create `platforms` array to store all platforms
- [ ] Define platform object with properties (x, y, width, height)
- [ ] Create `createPlatform(x, y, width, height)` function to generate platforms

### T4.2: Design level with platforms
- [ ] Define multiple platforms at different heights
- [ ] Create clear path from start to goal
- [ ] Ensure platforms are appropriately spaced for jumps
- [ ] Implement platforms of different sizes

### T4.3: Implement platform collision detection
- [ ] Create `checkPlatformCollision(character, platform)` function
- [ ] Implement AABB (Axis-Aligned Bounding Box) detection
- [ ] Detect collision from above (character lands on platform)
- [ ] Detect collision from below (character hits platform ceiling)
- [ ] Detect lateral collision (character hits platform side)

### T4.4: Implement platform physics
- [ ] Make character stop when landing on platform
- [ ] Prevent character from falling through platforms
- [ ] Allow character to jump from platforms
- [ ] Handle cases where character is between two platforms

### T4.5: Render platforms
- [ ] Create `drawPlatforms()` function to draw all platforms
- [ ] Apply distinctive visual styles to platforms
- [ ] Ensure platforms are clearly visible

---

## Phase 5: Obstacle System

### T5.1: Define obstacle structure
- [ ] Create `obstacles` array to store all obstacles
- [ ] Define obstacle object with properties (x, y, width, height, type)
- [ ] Create `createObstacle(x, y, width, height, type)` function to generate obstacles

### T5.2: Implement different obstacle types
- [ ] Create static obstacles (spikes, barriers)
- [ ] Implement moving obstacles (moving platforms, falling objects)
- [ ] Add obstacles with movement patterns (patrol, oscillation)

### T5.3: Implement obstacle collision detection
- [ ] Create `checkObstacleCollision(character, obstacle)` function
- [ ] Implement AABB detection for obstacles
- [ ] Detect collision from any direction

### T5.4: Implement obstacle collision consequences
- [ ] Create `handleObstacleCollision()` function
- [ ] Implement damage system (reduce lives/health)
- [ ] Implement option to restart level on collision
- [ ] Add visual/audio effect on collision

### T5.5: Render obstacles
- [ ] Create `drawObstacles()` function to draw all obstacles
- [ ] Apply distinctive and threatening visual styles
- [ ] Add animation to moving obstacles

---

## Phase 6: Enemy System

### T6.1: Define enemy structure
- [ ] Create `enemies` array to store all enemies
- [ ] Define enemy object with properties (x, y, width, height, velocityX, health, type)
- [ ] Create `createEnemy(x, y, type)` function to generate enemies

### T6.2: Implement basic enemy AI
- [ ] Create `updateEnemyAI(enemy)` function to update behavior
- [ ] Implement static enemies (that don't move)
- [ ] Implement enemies with patrol (back and forth movement)
- [ ] Implement enemies that chase the character (optional, advanced)

### T6.3: Implement enemy movement
- [ ] Create `moveEnemy(enemy)` function to update position
- [ ] Implement boundary detection for patrolling enemies
- [ ] Add direction change when enemy reaches boundaries
- [ ] Implement enemy collision with platforms

### T6.4: Implement enemy collision detection
- [ ] Create `checkEnemyCollision(character, enemy)` function
- [ ] Detect collision from above (character jumps on enemy)
- [ ] Detect collision from other sides (enemy damages character)

### T6.5: Implement enemy defeat system
- [ ] Create `defeatEnemy(enemy)` function to remove enemy
- [ ] Implement defeat mechanism (jump on top, attack, etc.)
- [ ] Add visual feedback when defeating enemy (animation, particles)
- [ ] Add audio feedback when defeating enemy (optional)
- [ ] Increment score when defeating enemy

### T6.6: Render enemies
- [ ] Create `drawEnemies()` function to draw all enemies
- [ ] Apply distinctive visual styles
- [ ] Add movement animation (optional)

---

## Phase 7: Level and Goal System

### T7.1: Define level goal
- [ ] Create `goal` object with properties (x, y, width, height)
- [ ] Position goal at end of level
- [ ] Ensure goal is clearly visible

### T7.2: Implement goal reach detection
- [ ] Create `checkGoalReached(character, goal)` function
- [ ] Implement collision detection with goal
- [ ] Change game state to VICTORY when goal is reached

### T7.3: Design complete level layout
- [ ] Position character starting point
- [ ] Place platforms in logical sequence
- [ ] Distribute obstacles strategically
- [ ] Place enemies in challenging positions
- [ ] Position goal at the end
- [ ] Ensure progression: start → platforms → obstacles → enemies → goal

### T7.4: Render goal
- [ ] Create `drawGoal()` function to draw the goal
- [ ] Apply distinctive and attractive visual styles
- [ ] Add visual effect (glow, animation) to highlight

---

## Phase 8: Game State System

### T8.1: Implement state machine
- [ ] Create `gameState` variable with possible values (START, PLAYING, GAME_OVER, VICTORY)
- [ ] Create `setGameState(newState)` function to change states
- [ ] Implement transition logic between states

### T8.2: Implement START state
- [ ] Create start screen (optional) or start immediately
- [ ] Show instructions or welcome message
- [ ] Wait for user input to begin

### T8.3: Implement PLAYING state
- [ ] Initialize all game elements
- [ ] Start game loop
- [ ] Activate character controls
- [ ] Play background music

### T8.4: Implement GAME_OVER state
- [ ] Detect game end conditions (no lives, fall off screen)
- [ ] Stop game loop
- [ ] Show "Game Over" message
- [ ] Show final score
- [ ] Offer restart option

### T8.5: Implement VICTORY state
- [ ] Detect when goal is reached
- [ ] Stop game loop
- [ ] Show victory message
- [ ] Show final score
- [ ] Offer restart option

### T8.6: Implement reset function
- [ ] Create `resetGame()` function to restart the game
- [ ] Reset character position
- [ ] Reset score and lives
- [ ] Reinitialize all game elements
- [ ] Return to START or PLAYING state

---

## Phase 9: UI and Visual Feedback System

### T9.1: Create scoring system
- [ ] Create `score` variable to store score
- [ ] Create `updateScore(points)` function to update score
- [ ] Display score on screen (HTML element or rendered)
- [ ] Increment score when defeating enemies
- [ ] Increment score when reaching milestones (optional)

### T9.2: Implement lives/health system
- [ ] Create `lives` or `health` variable to store lives/health
- [ ] Display lives/health on screen
- [ ] Reduce lives/health when colliding with obstacles or enemies
- [ ] Change to GAME_OVER state when lives/health reaches 0

### T9.3: Create UI elements
- [ ] Create UI container (score, lives, etc.)
- [ ] Style UI elements with CSS
- [ ] Position UI non-intrusively
- [ ] Ensure UI is visible but doesn't obstruct gameplay

### T9.4: Implement state messages
- [ ] Create function to show messages (Game Over, Victory, etc.)
- [ ] Style messages with CSS
- [ ] Add animations to messages (fade in/out, slide)

---

## Phase 10: Audio System

### T10.1: Implement background music loading
- [ ] Create `<audio>` element or use JavaScript `Audio()` API
- [ ] Load music from URL: https://fi.zophar.net/soundfiles/gameboy-advance-gsf/aladdin/30%20Unknown%20Song%201.mp3
- [ ] Implement error handling if audio fails to load
- [ ] Add console message if audio cannot be loaded

### T10.2: Implement music playback
- [ ] Create `playBackgroundMusic()` function to start music
- [ ] Configure music to play in loop
- [ ] Start music automatically when game begins
- [ ] Ensure music continues during gameplay

### T10.3: Implement audio controls (optional)
- [ ] Create mute/unmute button
- [ ] Implement `toggleMute()` function to silence/activate audio
- [ ] Save audio preference (optional, with localStorage)

### T10.4: Add sound effects (optional)
- [ ] Create function to play sound effects
- [ ] Add sound when jumping (optional)
- [ ] Add sound when defeating enemy (optional)
- [ ] Add sound when colliding with obstacle (optional)
- [ ] Add sound when reaching goal (optional)

---

## Phase 11: Styling and Visual Design

### T11.1: Style game area
- [ ] Apply CSS styles to game container
- [ ] Define background colors
- [ ] Ensure game is responsive (minimum 800x600)
- [ ] Center game on screen

### T11.2: Style character
- [ ] Apply distinctive colors to character
- [ ] Add borders or shadows for better visibility
- [ ] Ensure contrast with background

### T11.3: Style platforms
- [ ] Apply distinctive colors to platforms
- [ ] Add borders or visual effects
- [ ] Ensure they are clearly visible

### T11.4: Style obstacles
- [ ] Apply threatening/distinctive colors to obstacles
- [ ] Add visual effects (spikes, barriers, etc.)
- [ ] Ensure they are clearly identifiable as dangerous

### T11.5: Style enemies
- [ ] Apply distinctive colors to enemies
- [ ] Add visual effects to differentiate them
- [ ] Ensure they are clearly identifiable

### T11.6: Style goal
- [ ] Apply attractive and distinctive colors to goal
- [ ] Add visual effects (glow, animation, pulse)
- [ ] Ensure it is clearly visible as the objective

### T11.7: Style UI
- [ ] Apply styles to UI elements (score, lives)
- [ ] Ensure readability and visibility
- [ ] Add subtle visual effects

---

## Phase 12: Optimization and Edge Case Handling

### T12.1: Optimize performance
- [ ] Optimize game loop to maintain 60 FPS
- [ ] Reduce unnecessary calculations per frame
- [ ] Optimize collision detection
- [ ] Clean up non-visible DOM elements

### T12.2: Handle edge cases - Character off screen
- [ ] Detect when character falls outside game area
- [ ] Implement consequence (reduce life, restart level, game over)
- [ ] Prevent character from leaving through sides

### T12.3: Handle edge cases - Multiple simultaneous collisions
- [ ] Ensure collisions are handled correctly when there are multiple objects
- [ ] Prioritize collisions (platforms over enemies, etc.)
- [ ] Prevent multiple collision bugs

### T12.4: Handle edge cases - Audio
- [ ] Handle audio loading failure without breaking game
- [ ] Ensure game works without audio
- [ ] Handle browser autoplay policies

### T12.5: Handle edge cases - Input
- [ ] Prevent multiple jumps from accumulating
- [ ] Handle pressed keys when game is paused
- [ ] Ensure controls respond correctly

---

## Phase 13: Comments and Documentation

### T13.1: Add code comments
- [ ] Comment game initialization section
- [ ] Comment character controls and movement functions
- [ ] Comment physics and collision detection functions
- [ ] Comment enemy AI functions
- [ ] Comment game state management functions
- [ ] Comment rendering functions
- [ ] Comment audio functions

### T13.2: Organize code into logical sections
- [ ] Separate HTML code into clear sections
- [ ] Separate CSS code into sections (game area, character, platforms, etc.)
- [ ] Separate JavaScript code into logical sections with section comments
- [ ] Group related functions

### T13.3: Use descriptive names
- [ ] Review and improve variable names for clarity
- [ ] Review and improve function names for clarity
- [ ] Ensure consistency in naming conventions

---

## Phase 14: Testing and Compatibility

### T14.1: Testing in Chrome
- [ ] Test complete game in Google Chrome
- [ ] Verify all controls work
- [ ] Verify audio works
- [ ] Verify no console errors
- [ ] Verify performance (60 FPS)

### T14.2: Testing in Firefox
- [ ] Test complete game in Mozilla Firefox
- [ ] Verify audio compatibility
- [ ] Verify all controls work
- [ ] Verify no console errors

### T14.3: Testing in Safari
- [ ] Test complete game in Safari
- [ ] Verify audio compatibility
- [ ] Verify all controls work
- [ ] Verify no console errors

### T14.4: Testing in Edge
- [ ] Test complete game in Microsoft Edge
- [ ] Verify audio compatibility
- [ ] Verify all controls work
- [ ] Verify no console errors

### T14.5: Gameplay testing
- [ ] Test that character can jump between all platforms
- [ ] Test that obstacles work correctly
- [ ] Test that enemies can be defeated
- [ ] Test that goal can be reached
- [ ] Verify game is playable for a beginner

### T14.6: Edge case testing
- [ ] Test jumps at platform edges
- [ ] Test multiple rapid collisions
- [ ] Test when character falls off screen
- [ ] Test when audio doesn't load
- [ ] Test with different window sizes

---

## Phase 15: Final Review

### T15.1: Verify requirement compliance
- [ ] Verify game runs from index.html
- [ ] Verify everything is in a single HTML file
- [ ] Verify it uses only HTML, CSS and vanilla JavaScript
- [ ] Verify character jumps between platforms
- [ ] Verify character avoids obstacles
- [ ] Verify character defeats enemies
- [ ] Verify there is a complete level with goal
- [ ] Verify background music plays

### T15.2: Code review
- [ ] Review that code is well organized
- [ ] Review that there are adequate comments
- [ ] Review that names are descriptive
- [ ] Review that there is no unnecessary duplicate code

### T15.3: Visual review
- [ ] Verify all elements are clearly visible
- [ ] Verify there is good color contrast
- [ ] Verify game is visually appealing
- [ ] Verify UI is clear and non-intrusive

### T15.4: Preparation for delivery
- [ ] Verify index.html file is complete
- [ ] Verify game can be opened directly in browser
- [ ] Verify no external files are needed
- [ ] Perform final complete game test

---

## Task Summary

**Total Phases**: 15  
**Total Tasks**: ~120 technical tasks

### Implementation Priority:
1. **High**: Phases 1-4 (Base structure, rendering, character, platforms)
2. **Medium**: Phases 5-8 (Obstacles, enemies, level, states)
3. **Medium-High**: Phases 9-11 (UI, audio, styling)
4. **Low**: Phases 12-15 (Optimization, testing, review)

### Suggested Development Order:
1. Configure base structure and game loop
2. Implement character and basic controls
3. Add platforms and collisions
4. Implement obstacles and enemies
5. Create complete level with goal
6. Add game states and UI
7. Implement audio
8. Style and polish
9. Optimize and test

