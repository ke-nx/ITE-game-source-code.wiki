import pygame
import random
import uuid  # Import UUID module for generating unique identifiers

# Initialize Pygame
pygame.init()

# Game Constants
WIDTH, HEIGHT = 400, 600
BIRD_X = 50
JUMP_STRENGTH = -10
PIPE_WIDTH = 70

# Colors
WHITE = (255, 255, 255)
PINK = (255, 105, 180)
ORANGE = (255, 165, 0)  # Add orange for desert pipes
PURPLE = (160, 32, 240)  # Add purple for cyberpunk pipes
BLACK = (0, 0, 0)
RED = (255, 0, 0)
YELLOW = (255, 255, 0)
HIGHLIGHT = (255, 0, 0)
GREEN = (0, 200, 0)  # For real passage marking

# Create Game Window
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Flappy Bird Clone")

# Load Images
background_img1 = pygame.image.load("day.jpg")  
background_img1 = pygame.transform.scale(background_img1, (WIDTH, HEIGHT))

background_img2 = pygame.image.load("desert.png")  
background_img2 = pygame.transform.scale(background_img2, (WIDTH, HEIGHT))

# Add desert background for level 3
background_img_desert = pygame.image.load("desert.png")
background_img_desert = pygame.transform.scale(background_img_desert, (WIDTH, HEIGHT))

level_up_bg = pygame.image.load("day.jpg")  
level_up_bg = pygame.transform.scale(level_up_bg, (WIDTH, HEIGHT))

game_over_bg = pygame.image.load("day.jpg")  
game_over_bg = pygame.transform.scale(game_over_bg, (WIDTH, HEIGHT))

# Add underwater background for level 9
background_img_underwater = pygame.image.load("underwater.png")
background_img_underwater = pygame.transform.scale(background_img_underwater, (WIDTH, HEIGHT))

# Add cyberpunk background for levels 6-8
background_img_cyberpunk = pygame.image.load("cyberpunk.png")
background_img_cyberpunk = pygame.transform.scale(background_img_cyberpunk, (WIDTH, HEIGHT))

bird_img_1 = pygame.image.load("bird1.png")  
bird_img_1 = pygame.transform.scale(bird_img_1, (40, 30))

bird_img_2 = pygame.image.load("bird2.png")  # Load second bird image
bird_img_2 = pygame.transform.scale(bird_img_2, (40, 30))

# Fonts
font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", 20)  
title_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", 30)  
level_up_font = pygame.font.Font("upheavtt.ttf", 40)  
game_over_font = pygame.font.Font("upheavtt.ttf", 50)  

# Difficulty options
difficulties = ["Easy", "Medium", "Hard"]
difficulty_index = 1  

# Game mode options
game_modes = ["Single Player", "Multiplayer"]
game_mode_index = 0

# Add: Shrinking pipe parameters
SHRINKING_PIPE_CHANCE = 0.15  # 15% chance for a shrinking pipe
SHRINKING_GAP_MIN = 60
SHRINKING_GAP_MAX = 180
SHRINKING_GAP_SPEED = 2  # pixels per frame

# Laser Beam parameters for level 3
LASER_TARGET_TIME = 60      # frames to show targeting (2 seconds at 30fps)
LASER_FIRE_TIME = 30        # frames laser is active (1 second)
LASER_COOLDOWN = 120        # frames between laser events (4 seconds)
LASER_THICKNESS = 8
LASER_COLOR = (255, 0, 0)
LASER_WARNING_COLOR = (255, 255, 0)
LASER_X_START = 0
LASER_X_END = WIDTH

laser_state = "idle"        # "idle", "targeting", "firing"
laser_timer = 0
laser_y = None              # y position to fire at
laser_cooldown_timer = 0

# --- Add for Level 7: Second laser variables ---
laser2_state = "idle"
laser2_timer = 0
laser2_y = None
laser2_cooldown_timer = 0

# --- Add for Level 7: Laser trigger on every second pipe ---
level7_pipes_since_laser = 0
level7_laser_active = False  # True when lasers are in progress

# Difficulty selection screen
def select_difficulty():
    global difficulty_index

    heading_font = pygame.font.Font("title.ttf", 30)
    selecting = True
    while selecting:
        screen.blit(level_up_bg, (0, 0))  

        # Two-line title: "Select" and "Difficulty"
        title1 = "Select"
        title2 = "Difficulty"
        # Draw black border for both lines
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border1 = heading_font.render(title1, True, BLACK)
            border2 = heading_font.render(title2, True, BLACK)
            screen.blit(border1, (WIDTH // 2 - border1.get_width() // 2 + dx, HEIGHT // 2 - 120 + dy))
            screen.blit(border2, (WIDTH // 2 - border2.get_width() // 2 + dx, HEIGHT // 2 - 80 + dy))
        # Draw yellow title text
        t1 = heading_font.render(title1, True, YELLOW)
        t2 = heading_font.render(title2, True, YELLOW)
        screen.blit(t1, (WIDTH // 2 - t1.get_width() // 2, HEIGHT // 2 - 120))
        screen.blit(t2, (WIDTH // 2 - t2.get_width() // 2, HEIGHT // 2 - 80))

        # Display difficulty options (bold with black border)
        for i, difficulty in enumerate(difficulties):
            color = HIGHLIGHT if i == difficulty_index else WHITE
            for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
                border_text = font.render(difficulty, True, BLACK)
                screen.blit(border_text, (WIDTH // 2 - border_text.get_width() // 2 + dx, HEIGHT // 2 + 10 + i * 40 + dy))
            text = font.render(difficulty, True, color)
            screen.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 2 + 10 + i * 40))

        pygame.display.update()

        # Handle input
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key in (pygame.K_DOWN, pygame.K_s):
                    difficulty_index = (difficulty_index + 1) % len(difficulties)
                if event.key in (pygame.K_UP, pygame.K_w):
                    difficulty_index = (difficulty_index - 1) % len(difficulties)
                if event.key == pygame.K_RETURN:
                    selecting = False

# Function to handle game mode selection
def select_game_mode():
    global game_mode_index

    heading_font = pygame.font.Font("title.ttf", 30)
    selecting = True
    while selecting:
        screen.blit(level_up_bg, (0, 0))

        # Two-line title: "Select" and "Game Mode"
        title1 = "Select"
        title2 = "Game Mode"
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border1 = heading_font.render(title1, True, BLACK)
            border2 = heading_font.render(title2, True, BLACK)
            screen.blit(border1, (WIDTH // 2 - border1.get_width() // 2 + dx, HEIGHT // 2 - 120 + dy))
            screen.blit(border2, (WIDTH // 2 - border2.get_width() // 2 + dx, HEIGHT // 2 - 80 + dy))
        t1 = heading_font.render(title1, True, YELLOW)
        t2 = heading_font.render(title2, True, YELLOW)
        screen.blit(t1, (WIDTH // 2 - t1.get_width() // 2, HEIGHT // 2 - 120))
        screen.blit(t2, (WIDTH // 2 - t2.get_width() // 2, HEIGHT // 2 - 80))

        # Display game mode options (bold with black border)
        for i, mode in enumerate(game_modes):
            color = HIGHLIGHT if i == game_mode_index else WHITE
            for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
                border_text = font.render(mode, True, BLACK)
                screen.blit(border_text, (WIDTH // 2 - border_text.get_width() // 2 + dx, HEIGHT // 2 + 10 + i * 40 + dy))
            text = font.render(mode, True, color)
            screen.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 2 + 10 + i * 40))

        pygame.display.update()

        # Handle input
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key in (pygame.K_DOWN, pygame.K_s):
                    game_mode_index = (game_mode_index + 1) % len(game_modes)
                if event.key in (pygame.K_UP, pygame.K_w):
                    game_mode_index = (game_mode_index - 1) % len(game_modes)
                if event.key == pygame.K_RETURN:
                    selecting = False  # Proceed to difficulty selection

# Function to handle difficulty and game mode selection
def select_difficulty_and_mode():
    global difficulty_index, game_mode_index

    heading_font = pygame.font.Font("title.ttf", 30)
    selecting = True
    stage = 0  # 0: Difficulty, 1: Game Mode
    while selecting:
        screen.blit(level_up_bg, (0, 0))

        if stage == 0:  # Difficulty selection
            # Two-line title: "Select" and "Difficulty"
            title1 = "Select"
            title2 = "Difficulty"
            for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
                border1 = heading_font.render(title1, True, BLACK)
                border2 = heading_font.render(title2, True, BLACK)
                screen.blit(border1, (WIDTH // 2 - border1.get_width() // 2 + dx, HEIGHT // 2 - 120 + dy))
                screen.blit(border2, (WIDTH // 2 - border2.get_width() // 2 + dx, HEIGHT // 2 - 80 + dy))
            t1 = heading_font.render(title1, True, YELLOW)
            t2 = heading_font.render(title2, True, YELLOW)
            screen.blit(t1, (WIDTH // 2 - t1.get_width() // 2, HEIGHT // 2 - 120))
            screen.blit(t2, (WIDTH // 2 - t2.get_width() // 2, HEIGHT // 2 - 80))

            # Display difficulty options (bold with black border)
            for i, difficulty in enumerate(difficulties):
                color = HIGHLIGHT if i == difficulty_index else WHITE
                for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
                    border_text = font.render(difficulty, True, BLACK)
                    screen.blit(border_text, (WIDTH // 2 - border_text.get_width() // 2 + dx, HEIGHT // 2 + 10 + i * 40 + dy))
                text = font.render(difficulty, True, color)
                screen.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 2 + 10 + i * 40))

        elif stage == 1:  # Game mode selection
            # Two-line title: "Select" and "Game Mode"
            title1 = "Select"
            title2 = "Game Mode"
            for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
                border1 = heading_font.render(title1, True, BLACK)
                border2 = heading_font.render(title2, True, BLACK)
                screen.blit(border1, (WIDTH // 2 - border1.get_width() // 2 + dx, HEIGHT // 2 - 120 + dy))
                screen.blit(border2, (WIDTH // 2 - border2.get_width() // 2 + dx, HEIGHT // 2 - 80 + dy))
            t1 = heading_font.render(title1, True, YELLOW)
            t2 = heading_font.render(title2, True, YELLOW)
            screen.blit(t1, (WIDTH // 2 - t1.get_width() // 2, HEIGHT // 2 - 120))
            screen.blit(t2, (WIDTH // 2 - t2.get_width() // 2, HEIGHT // 2 - 80))

            # Display game mode options (bold with black border)
            for i, mode in enumerate(game_modes):
                color = HIGHLIGHT if i == game_mode_index else WHITE
                for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
                    border_text = font.render(mode, True, BLACK)
                    screen.blit(border_text, (WIDTH // 2 - border_text.get_width() // 2 + dx, HEIGHT // 2 + 10 + i * 40 + dy))
                text = font.render(mode, True, color)
                screen.blit(text, (WIDTH // 2 - text.get_width() // 2, HEIGHT // 2 + 10 + i * 40))

        pygame.display.update()

        # Handle input
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key in (pygame.K_DOWN, pygame.K_s):
                    game_mode_index = (game_mode_index + 1) % len(game_modes)
                if event.key in (pygame.K_UP, pygame.K_w):
                    game_mode_index = (game_mode_index - 1) % len(game_modes)
                if event.key == pygame.K_RETURN:
                    selecting = False  # Proceed to player ID input

# Function to get player ID without a separate slide
def get_player_id():
    global player_uid
    input_text = ""
    while True:
        # Header lines
        header1 = "Generate Player's"
        header2 = "ID"
        # Use title.ttf for header, bold yellow with black border
        font_size = 32
        header_font = pygame.font.Font("title.ttf", font_size)
        while (header_font.size(header1)[0] > WIDTH - 20 or header_font.size(header2)[0] > WIDTH - 20) and font_size > 10:
            font_size -= 1
            header_font = pygame.font.Font("title.ttf", font_size)

        # Use main menu background (day.jpg)
        screen.blit(level_up_bg, (0, 0))

        # Draw header with black border and yellow text (bold effect by border)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border1 = header_font.render(header1, True, BLACK)
            border2 = header_font.render(header2, True, BLACK)
            screen.blit(border1, (WIDTH // 2 - border1.get_width() // 2 + dx, HEIGHT // 2 - 120 + dy))
            screen.blit(border2, (WIDTH // 2 - border2.get_width() // 2 + dx, HEIGHT // 2 - 80 + dy))
        header1_render = header_font.render(header1, True, YELLOW)
        header2_render = header_font.render(header2, True, YELLOW)
        screen.blit(header1_render, (WIDTH // 2 - header1_render.get_width() // 2, HEIGHT // 2 - 120))
        screen.blit(header2_render, (WIDTH // 2 - header2_render.get_width() // 2, HEIGHT // 2 - 80))

        # Prompt lines (same style as title/select screens: yellow with black border, two lines, title.ttf)
        prompt_line1 = "Enter Player ID"
        prompt_line2 = "or Press G to Generate"
        prompt_font_size = 30
        prompt_font = pygame.font.Font("title.ttf", prompt_font_size)
        while (prompt_font.size(prompt_line1)[0] > WIDTH - 20 or prompt_font.size(prompt_line2)[0] > WIDTH - 20) and prompt_font_size > 10:
            prompt_font_size -= 1
            prompt_font = pygame.font.Font("title.ttf", prompt_font_size)
        # Draw prompt lines with black border for both lines
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_prompt1 = prompt_font.render(prompt_line1, True, BLACK)
            screen.blit(border_prompt1, (WIDTH // 2 - border_prompt1.get_width() // 2 + dx, HEIGHT // 2 - 40 + dy))
            border_prompt2 = prompt_font.render(prompt_line2, True, BLACK)
            screen.blit(border_prompt2, (WIDTH // 2 - border_prompt2.get_width() // 2 + dx, HEIGHT // 2 - 10 + dy))
        # Draw yellow prompt text
        prompt1_render = prompt_font.render(prompt_line1, True, YELLOW)
        prompt2_render = prompt_font.render(prompt_line2, True, YELLOW)
        screen.blit(prompt1_render, (WIDTH // 2 - prompt1_render.get_width() // 2, HEIGHT // 2 - 40))
        screen.blit(prompt2_render, (WIDTH // 2 - prompt2_render.get_width() // 2, HEIGHT // 2 - 10))

        # Input text (with black border)
        input_display = font.render(input_text, True, WHITE)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_input = font.render(input_text, True, BLACK)
            screen.blit(border_input, (WIDTH // 2 - border_input.get_width() // 2 + dx, HEIGHT // 2 + 20 + dy))
        screen.blit(input_display, (WIDTH // 2 - input_display.get_width() // 2, HEIGHT // 2 + 20))
        pygame.display.update()

        # Handle input
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  # Confirm input
                    if input_text.strip():
                        player_uid = input_text.strip()
                    else:
                        player_uid = str(uuid.uuid4())[:8]  # Generate ID if empty
                    return
                elif event.key == pygame.K_BACKSPACE:  # Handle backspace
                    input_text = input_text[:-1]
                elif event.key == pygame.K_g:  # Generate ID
                    player_uid = str(uuid.uuid4())[:8]  # Generate 8-char ID
                    return
                else:  # Add character to input
                    input_text += event.unicode

# Function to get player IDs for multiplayer
def get_player_ids():
    global player_uid, player_uid_2
    input_text_1 = ""
    input_text_2 = ""
    multiplayer = game_mode_index == 1  # Check if Multiplayer mode is selected

    while True:
        # Prompt text
        prompt_text_1 = "Enter Player 1 ID or Press G to Generate:"
        prompt_text_2 = "Enter Player 2 ID or Press G to Generate:" if multiplayer else ""

        # Dynamically adjust font size for the prompt text
        font_size = 20
        dynamic_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", font_size)
        while dynamic_font.size(prompt_text_1)[0] > WIDTH - 20:  # Ensure text fits within the screen width
            font_size -= 1
            dynamic_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", font_size)

        # Render the prompt text and input text
        prompt_rendered_1 = dynamic_font.render(prompt_text_1, True, WHITE)
        input_display_1 = font.render(input_text_1, True, WHITE)

        # Use main menu background (day.jpg)
        screen.blit(level_up_bg, (0, 0))
        screen.blit(prompt_rendered_1, (WIDTH // 2 - prompt_rendered_1.get_width() // 2, HEIGHT // 2 - 100))
        screen.blit(input_display_1, (WIDTH // 2 - input_display_1.get_width() // 2, HEIGHT // 2 - 70))

        if multiplayer:
            prompt_rendered_2 = dynamic_font.render(prompt_text_2, True, WHITE)
            input_display_2 = font.render(input_text_2, True, WHITE)
            screen.blit(prompt_rendered_2, (WIDTH // 2 - prompt_rendered_2.get_width() // 2, HEIGHT // 2))
            screen.blit(input_display_2, (WIDTH // 2 - input_display_2.get_width() // 2, HEIGHT // 2 + 30))

        pygame.display.update()

        # Handle input
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  # Confirm input
                    if input_text_1.strip():
                        player_uid = input_text_1.strip()
                    else:
                        player_uid = str(uuid.uuid4())[:8]  # Generate ID if empty

                    if multiplayer:
                        if input_text_2.strip():
                            player_uid_2 = input_text_2.strip()
                        else:
                            player_uid_2 = str(uuid.uuid4())[:8]  # Generate ID if empty
                    return
                elif event.key == pygame.K_BACKSPACE:  # Handle backspace
                    if multiplayer and input_text_2:
                        input_text_2 = input_text_2[:-1]
                    elif not multiplayer or not input_text_2:
                        input_text_1 = input_text_1[:-1]
                elif event.key == pygame.K_g:  # Generate IDs
                    player_uid = str(uuid.uuid4())[:8]  # Generate 8-char ID
                    if multiplayer:
                        player_uid_2 = str(uuid.uuid4())[:8]  # Generate 8-char ID
                    return
                else:  # Add character to input
                    if multiplayer and len(input_text_1) >= 1:
                        input_text_2 += event.unicode
                    else:
                        input_text_1 += event.unicode

# --- Startup Title Screen ---
def show_title_screen():
    showing = True
    # Use upheavtt.ttf for the title
    title_font_upheav = pygame.font.Font("title.ttf", 40)
    while showing:
        screen.blit(level_up_bg, (0, 0))
        # Two-line title: "Flapping" and "Bird"
        title_text1 = "Flapping"
        title_text2 = "Bird"
        # Draw black border for both lines
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border1 = title_font_upheav.render(title_text1, True, BLACK)
            border2 = title_font_upheav.render(title_text2, True, BLACK)
            screen.blit(border1, (WIDTH // 2 - border1.get_width() // 2 + dx, HEIGHT // 2 - 90 + dy))
            screen.blit(border2, (WIDTH // 2 - border2.get_width() // 2 + dx, HEIGHT // 2 - 30 + dy))
        # Draw yellow title text
        title1 = title_font_upheav.render(title_text1, True, YELLOW)
        title2 = title_font_upheav.render(title_text2, True, YELLOW)
        screen.blit(title1, (WIDTH // 2 - title1.get_width() // 2, HEIGHT // 2 - 90))
        screen.blit(title2, (WIDTH // 2 - title2.get_width() // 2, HEIGHT // 2 - 30))
        # Start button (bold with black border), moved lower
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_start = font.render("Press ENTER to Start", True, BLACK)
            screen.blit(border_start, (WIDTH // 2 - border_start.get_width() // 2 + dx, HEIGHT // 2 + 70 + dy))
        start_text = font.render("Press ENTER to Start", True, WHITE)
        screen.blit(start_text, (WIDTH // 2 - start_text.get_width() // 2, HEIGHT // 2 + 70))
        pygame.display.update()
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:
                    showing = False

# --- Call the title screen before anything else ---
show_title_screen()

# Add a flag to alternate decoy and normal pipes in level 4
next_pipe_is_decoy = True

# Wider gap for level 3-5
def get_pipe_gap(level, base_gap):
    if 3 <= level <= 5:
        return int(base_gap * 1.25)
    return base_gap

# Function to Generate New Pipes
def generate_pipe():
    global next_pipe_is_decoy
    pipe_height = random.randint(100, 400)
    gap = get_pipe_gap(level, pipe_gap)
    # Level 4: alternate between double-gap (decoy) and normal pipes
    if level == 4:
        if next_pipe_is_decoy:
            real_gap_idx = random.choice([0, 1])
            min_gap = 80
            max_gap = 140
            gap1_y = random.randint(80, HEIGHT - 2 * gap - 120)
            gap2_y = gap1_y + gap + random.randint(40, 80)
            pipes.append([WIDTH, [gap1_y, gap2_y], real_gap_idx, gap])
        else:
            pipes.append([WIDTH, pipe_height, False, gap, 0])
        next_pipe_is_decoy = not next_pipe_is_decoy
    elif level == 5:
        pipes.append([WIDTH, pipe_height, False, gap, 0])
    elif level == 6:
        pipes.append([WIDTH, pipe_height, True, SHRINKING_GAP_MAX, -SHRINKING_GAP_SPEED])
    elif level == 3:
        pipes.append([WIDTH, pipe_height, False, gap, 0])
    elif level >= 2:
        pipes.append([WIDTH, pipe_height, True, SHRINKING_GAP_MAX, -SHRINKING_GAP_SPEED])
    elif level == 8:
        pipes.append([WIDTH, pipe_height, True, SHRINKING_GAP_MAX, -SHRINKING_GAP_SPEED])
    elif level == 10:
        if next_pipe_is_decoy:
            real_gap_idx = random.choice([0, 1])
            smaller_gap = max(20, pipe_gap - 130)
            gap1_y = random.randint(60, HEIGHT - 2 * smaller_gap - 100)
            gap2_y = gap1_y + smaller_gap + random.randint(20, 40)
            pipes.append([WIDTH, [gap1_y, gap2_y], real_gap_idx, smaller_gap])
        else:
            smaller_gap = max(20, pipe_gap - 130)
            pipes.append([WIDTH, pipe_height, False, smaller_gap, 0])
        next_pipe_is_decoy = not next_pipe_is_decoy
        pipe_speed = 7  # Increase pipe speed for level 10
    else:
        pipes.append([WIDTH, pipe_height, False, pipe_gap, 0])

# Function to Display Game Over message
def display_game_over():
    game_over_text = game_over_font.render("GAME OVER", True, RED)
    screen.blit(game_over_text, (WIDTH // 2 - game_over_text.get_width() // 2, HEIGHT // 2 - 100))

    # Display current score and high score
    score_text = font.render(f"Score: {score_1}", True, WHITE)
    screen.blit(score_text, (WIDTH // 2 - score_text.get_width() // 2, HEIGHT // 2 + 20))

    high_score_text = font.render(f"High Score: {high_score}", True, WHITE)
    screen.blit(high_score_text, (WIDTH // 2 - high_score_text.get_width() // 2, HEIGHT // 2 + 50))

    # Adjust font size
    uid_font_size = 20
    uid_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", uid_font_size)
    uid_text = f"Player UID: {player_uid}"
    uid_lines = []
    while uid_font.size(uid_text)[0] > WIDTH - 40:  
        split_index = len(uid_text) // 2
        while uid_font.size(uid_text[:split_index])[0] > WIDTH - 40:
            split_index -= 1
        uid_lines.append(uid_text[:split_index])
        uid_text = uid_text[split_index:]
    uid_lines.append(uid_text)

    # Display Player UID in multiple lines
    for i, line in enumerate(uid_lines):
        uid_rendered = uid_font.render(line, True, WHITE)
        screen.blit(uid_rendered, (WIDTH // 2 - uid_rendered.get_width() // 2, HEIGHT // 2 + 80 + i * 25))

    # Display Try Again and Main Menu options
    try_again_text = font.render("Press ENTER to Try Again", True, WHITE)
    main_menu_text = font.render("Press ESC to go to Main Menu", True, WHITE)
    screen.blit(try_again_text, (WIDTH // 2 - try_again_text.get_width() // 2, HEIGHT // 2 + 120))
    screen.blit(main_menu_text, (WIDTH // 2 - main_menu_text.get_width() // 2, HEIGHT // 2 + 160))

# Function to display the welcome banner
def display_welcome_banner():
    global player_uid, player_uid_2, game_mode_index
    welcome = True
    # Use title.ttf for the welcome font
    welcome_font_size = 40
    welcome_font = pygame.font.Font("title.ttf", welcome_font_size)
    while welcome:
        # Use main menu background (day.jpg)
        screen.blit(level_up_bg, (0, 0))

        # Determine the welcome text based on game mode
        if game_mode_index == 0:  # Single Player
            truncated_player_id = player_uid[:6]
            welcome_line1 = "Welcome,"
            welcome_line2 = f"{truncated_player_id}!"
        else:  # Multiplayer
            truncated_player_id_1 = player_uid[:6]
            truncated_player_id_2 = player_uid_2[:6]
            welcome_line1 = "Welcome,"
            welcome_line2 = f"{truncated_player_id_1} and {truncated_player_id_2}!"

        # Dynamically adjust font size to fit the screen
        font_size = welcome_font_size
        font1 = pygame.font.Font("title.ttf", font_size)
        font2 = pygame.font.Font("title.ttf", font_size)
        while (font1.size(welcome_line1)[0] > WIDTH - 20 or font2.size(welcome_line2)[0] > WIDTH - 20) and font_size > 10:
            font_size -= 1
            font1 = pygame.font.Font("title.ttf", font_size)
            font2 = pygame.font.Font("title.ttf", font_size)

        # Draw black border for both lines
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border1 = font1.render(welcome_line1, True, BLACK)
            border2 = font2.render(welcome_line2, True, BLACK)
            screen.blit(border1, (WIDTH // 2 - border1.get_width() // 2 + dx, HEIGHT // 2 - 90 + dy))
            screen.blit(border2, (WIDTH // 2 - border2.get_width() // 2 + dx, HEIGHT // 2 - 30 + dy))
        # Draw yellow welcome text
        welcome1 = font1.render(welcome_line1, True, YELLOW)
        welcome2 = font2.render(welcome_line2, True, YELLOW)
        screen.blit(welcome1, (WIDTH // 2 - welcome1.get_width() // 2, HEIGHT // 2 - 90))
        screen.blit(welcome2, (WIDTH // 2 - welcome2.get_width() // 2, HEIGHT // 2 - 30))

        # Start text (white, with black border, font: VCR_OSD_MONO)
        start_text = font.render("Press ENTER to Start", True, WHITE)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_start = font.render("Press ENTER to Start", True, BLACK)
            screen.blit(border_start, (WIDTH // 2 - border_start.get_width() // 2 + dx, HEIGHT // 2 + 40 + dy))
        screen.blit(start_text, (WIDTH // 2 - start_text.get_width() // 2, HEIGHT // 2 + 40))

        pygame.display.update()

        # Handle input to proceed
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  # Start the game
                    welcome = False

# Function 
def display_scores():
    total_score_text = font.render(f"Total Score: {score_1}", True, WHITE)
    high_score_text = font.render(f"Highest Score: {high_score}", True, WHITE)
    rank_text = font.render(f"Rank: {'Beginner' if score_1 < 100 else 'Pro'}", True, WHITE) 
    screen.blit(total_score_text, (10, 70))
    screen.blit(high_score_text, (10, 100))
    screen.blit(rank_text, (10, 130))

# Function to handle pause and skip
def handle_pause():
    paused = True
    skip_level = False
    while paused:
        # Match background to current level
        if level == 9 or level == 10:
            screen.blit(background_img_underwater, (0, 0))
        elif level >= 6 and level < 9:
            screen.blit(background_img_cyberpunk, (0, 0))
        elif level >= 3 and level < 6:
            screen.blit(background_img_desert, (0, 0))
        elif level < 3:
            screen.blit(background_img1, (0, 0))
        else:
            screen.blit(background_img2, (0, 0))

        # Use upheavtt.ttf for the title, yellow with black border
        pause_title_font = pygame.font.Font("upheavtt.ttf", 40)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_pause = pause_title_font.render("Game Paused", True, BLACK)
            screen.blit(border_pause, (WIDTH // 2 - border_pause.get_width() // 2 + dx, HEIGHT // 2 - 80 + dy))
        pause_text = pause_title_font.render("Game Paused", True, YELLOW)
        screen.blit(pause_text, (WIDTH // 2 - pause_text.get_width() // 2, HEIGHT // 2 - 80))

        # Resume and skip texts, white with black border
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_resume = font.render("Press ENTER to Resume", True, BLACK)
            border_skip = font.render("Press S to Skip Level", True, BLACK)
            screen.blit(border_resume, (WIDTH // 2 - border_resume.get_width() // 2 + dx, HEIGHT // 2 + 20 + dy))
            screen.blit(border_skip, (WIDTH // 2 - border_skip.get_width() // 2 + dx, HEIGHT // 2 + 50 + dy))
        resume_text = font.render("Press ENTER to Resume", True, WHITE)
        skip_text = font.render("Press S to Skip Level", True, WHITE)
        screen.blit(resume_text, (WIDTH // 2 - resume_text.get_width() // 2, HEIGHT // 2 + 20))
        screen.blit(skip_text, (WIDTH // 2 - skip_text.get_width() // 2, HEIGHT // 2 + 50))

        pygame.display.update()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  
                    paused = False
                if event.key == pygame.K_s:  
                    skip_level = True
                    paused = False
    return skip_level

# Show game mode selection
select_game_mode()

# Show difficulty selection
select_difficulty()

# Get player IDs based on game mode
get_player_ids()

# Display the welcome banner
display_welcome_banner()

# Set game variables based on selected difficulty
if difficulty_index == 0:  
    gravity = 0.6
    pipe_speed = 2
    pipe_gap = 180
elif difficulty_index == 1:  
    gravity = 0.9
    pipe_speed = 3
    pipe_gap = 150
else:  
    gravity = 1.2
    pipe_speed = 5  # Increase pipe speed for hard
    pipe_gap = 90   # Decrease pipe gap for hard

# Game Variables
bird_y_1 = HEIGHT // 2
bird_velocity_1 = 0
bird_y_2 = HEIGHT // 2
bird_velocity_2 = 0
pipes = []
score_1 = 0
score_2 = 0
passed_pipes = []
level = 0
level_up_timer = 0
level_up_display = False
game_over = False
high_score = 0

# Fade transition variables
fade_transition = False
fade_start_time = 0
FADE_DURATION = 1000  # milliseconds
fade_from_bg = None
fade_to_bg = None
fade_from_pipe_color = None
fade_to_pipe_color = None

# Function to reset game variables
def reset_game():
    global bird_y_1, bird_velocity_1, bird_y_2, bird_velocity_2, pipes, score_1, score_2, passed_pipes, level, level_up_timer, level_up_display, game_over, next_pipe_is_decoy
    bird_y_1 = HEIGHT // 2
    bird_velocity_1 = 0
    bird_y_2 = HEIGHT // 2
    bird_velocity_2 = 0
    pipes = []
    score_1 = 0
    score_2 = 0
    passed_pipes = []
    level = 0
    level_up_timer = 0
    level_up_display = False
    game_over = False
    next_pipe_is_decoy = True  # Reset alternation on new game
    generate_pipe()

# Function to Display Game Over Screen
def display_game_over_screen():
    global game_over, high_score

    # Update high score
    if score_1 > high_score:
        high_score = score_1
    if game_mode_index == 1 and score_2 > high_score:
        high_score = score_2

    while game_over:
        # Display Game Over Background based on level
        if level == 9 or level == 10:
            screen.blit(background_img_underwater, (0, 0))
        elif level >= 6 and level < 9:
            screen.blit(background_img_cyberpunk, (0, 0))
        elif level >= 3 and level < 6:
            screen.blit(background_img_desert, (0, 0))
        elif level < 3:
            screen.blit(background_img1, (0, 0))
        else:
            screen.blit(background_img2, (0, 0))

        # Display "GAME OVER" text (bold with black border)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_game_over = game_over_font.render("GAME OVER", True, BLACK)
            screen.blit(border_game_over, (WIDTH // 2 - border_game_over.get_width() // 2 + dx, HEIGHT // 2 - 100 + dy))
        game_over_text = game_over_font.render("GAME OVER", True, RED)
        screen.blit(game_over_text, (WIDTH // 2 - game_over_text.get_width() // 2, HEIGHT // 2 - 100))

        # Display current score (bold with black border)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_score = font.render(f"Score: {score_1}", True, BLACK)
            screen.blit(border_score, (WIDTH // 2 - border_score.get_width() // 2 + dx, HEIGHT // 2 - 20 + dy))
        score_text = font.render(f"Score: {score_1}", True, WHITE)
        screen.blit(score_text, (WIDTH // 2 - score_text.get_width() // 2, HEIGHT // 2 - 20))

        # Display high score (bold with black border, yellow text)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_high_score = font.render(f"High Score: {high_score}", True, BLACK)
            screen.blit(border_high_score, (WIDTH // 2 - border_high_score.get_width() // 2 + dx, HEIGHT // 2 + 20 + dy))
        high_score_text = font.render(f"High Score: {high_score}", True, YELLOW)
        screen.blit(high_score_text, (WIDTH // 2 - high_score_text.get_width() // 2, HEIGHT // 2 + 20))

        # Display options for "Play Again" and "Main Menu" (bold with black border)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_play_again = font.render("Press ENTER to Play Again", True, BLACK)
            border_main_menu = font.render("Press ESC to Main Menu", True, BLACK)
            screen.blit(border_play_again, (WIDTH // 2 - border_play_again.get_width() // 2 + dx, HEIGHT // 2 + 80 + dy))
            screen.blit(border_main_menu, (WIDTH // 2 - border_main_menu.get_width() // 2 + dx, HEIGHT // 2 + 120 + dy))
        play_again_text = font.render("Press ENTER to Play Again", True, WHITE)
        main_menu_text = font.render("Press ESC to Main Menu", True, WHITE)
        screen.blit(play_again_text, (WIDTH // 2 - play_again_text.get_width() // 2, HEIGHT // 2 + 80))
        screen.blit(main_menu_text, (WIDTH // 2 - main_menu_text.get_width() // 2, HEIGHT // 2 + 120))

        pygame.display.update()

        # Handle input for "Play Again" or "Main Menu"
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  # Restart game
                    reset_game()
                    game_over = False
                elif event.key == pygame.K_ESCAPE:  # Go to main menu
                    select_game_mode()
                    select_difficulty()
                    reset_game()
                    game_over = False

# Main Game Loop
clock = pygame.time.Clock()
generate_pipe()

while True:
    if game_over:
        display_game_over_screen()
    else:
        # Fade transition logic
        if fade_transition:
            now = pygame.time.get_ticks()
            elapsed = now - fade_start_time
            if elapsed >= FADE_DURATION:
                fade_transition = False
                # Draw new background fully
                screen.blit(fade_to_bg, (0, 0))
                current_pipe_color = fade_to_pipe_color if fade_to_pipe_color else PINK
            else:
                # Blend backgrounds
                alpha = int(255 * (elapsed / FADE_DURATION))
                temp_bg = fade_to_bg.copy()
                temp_bg.set_alpha(alpha)
                screen.blit(fade_from_bg, (0, 0))
                screen.blit(temp_bg, (0, 0))
                # Smooth pipe color blend
                if fade_from_pipe_color and fade_to_pipe_color:
                    t = elapsed / FADE_DURATION
                    current_pipe_color = (
                        int(fade_from_pipe_color[0] + (fade_to_pipe_color[0] - fade_from_pipe_color[0]) * t),
                        int(fade_from_pipe_color[1] + (fade_to_pipe_color[1] - fade_from_pipe_color[1]) * t),
                        int(fade_from_pipe_color[2] + (fade_to_pipe_color[2] - fade_from_pipe_color[2]) * t),
                    )
                else:
                    current_pipe_color = PINK
        else:
            # Change background and pipe color based on level
            if level == 9 or level == 10:
                screen.blit(background_img_underwater, (0, 0))
                current_pipe_color = (0, 128, 255)  # Blue for underwater
            elif level >= 6 and level < 9:
                screen.blit(background_img_cyberpunk, (0, 0))
                current_pipe_color = PURPLE
            elif level >= 3 and level < 6:
                screen.blit(background_img_desert, (0, 0))
                current_pipe_color = ORANGE  # Always orange for level 3-5
            elif level < 3:
                screen.blit(background_img1, (0, 0))
                current_pipe_color = PINK
            else:
                screen.blit(background_img2, (0, 0))
                current_pipe_color = PINK

        # Event Handling
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                # For level 9 and 10, weaker flapping power
                if level == 9 or level == 10:
                    if event.key == pygame.K_SPACE:
                        bird_velocity_1 = -5  # Slightly stronger jump for level 10
                    if game_mode_index == 1 and event.key == pygame.K_w:
                        bird_velocity_2 = -5
                else:
                    if event.key == pygame.K_SPACE:
                        bird_velocity_1 = JUMP_STRENGTH
                    if game_mode_index == 1 and event.key == pygame.K_w:
                        bird_velocity_2 = JUMP_STRENGTH
                if event.key == pygame.K_p:
                    skip = handle_pause()
                    if skip:
                        # Advance to next level
                        new_level = max(score_1, score_2) // 50 + 1
                        if new_level <= 10:
                            # Set score to just reach the next level
                            score_1 = new_level * 50
                            if game_mode_index == 1:
                                score_2 = new_level * 50
                            # Start fade transition if crossing to level 3
                            if level < 3 and new_level == 3:
                                fade_transition = True
                                fade_start_time = pygame.time.get_ticks()
                                fade_from_bg = background_img1
                                fade_to_bg = background_img_desert
                            elif level < 3 and new_level > 3:
                                # If skipping past level 3, fade to desert then to city
                                fade_transition = True
                                fade_start_time = pygame.time.get_ticks()
                                fade_from_bg = background_img1
                                fade_to_bg = background_img_desert
                                # After fade, immediately fade to city (handled in main loop)
                                # You may want to set a flag if you want to chain transitions
                            elif level == 3 and new_level > 3:
                                fade_transition = True
                                fade_start_time = pygame.time.get_ticks()
                                fade_from_bg = background_img_desert
                                fade_to_bg = background_img2
                            level = new_level
                            level_up_display = True
                            level_up_timer = pygame.time.get_ticks()
                        # Clear pipes to avoid instant collision
                        pipes.clear()
                        generate_pipe()
                        passed_pipes.clear()

        # Bird Movement
        bird_velocity_1 += gravity
        bird_y_1 += bird_velocity_1
        if game_mode_index == 1:  # Multiplayer
            bird_velocity_2 += gravity
            bird_y_2 += bird_velocity_2

        # Draw Birds
        screen.blit(bird_img_1, (BIRD_X, bird_y_1))  # Player 1 bird
        if game_mode_index == 1:  # Multiplayer
            screen.blit(bird_img_2, (BIRD_X + 50, bird_y_2))  # Player 2 bird

        # Laser logic for level 3, 6, 7, and 10
        if level == 3 or level == 6 or level == 10:
            if laser_state == "idle":
                laser_cooldown_timer += 1
                if laser_cooldown_timer >= LASER_COOLDOWN:
                    laser_state = "targeting"
                    laser_timer = 0
                    laser_y = int(bird_y_1 + 15)
                    laser_cooldown_timer = 0
            elif laser_state == "targeting":
                laser_timer += 1
                pygame.draw.line(screen, LASER_WARNING_COLOR, (LASER_X_START, laser_y), (LASER_X_END, laser_y), 2)
                if laser_timer >= LASER_TARGET_TIME:
                    laser_state = "firing"
                    laser_timer = 0
            elif laser_state == "firing":
                laser_timer += 1
                pygame.draw.line(screen, LASER_COLOR, (LASER_X_START, laser_y), (LASER_X_END, laser_y), LASER_THICKNESS)
                bird1_rect = pygame.Rect(BIRD_X, bird_y_1, 40, 30)
                laser_rect = pygame.Rect(LASER_X_START, laser_y - LASER_THICKNESS // 2, LASER_X_END, LASER_THICKNESS)
                if bird1_rect.colliderect(laser_rect):
                    game_over = True
                if game_mode_index == 1:
                    bird2_rect = pygame.Rect(BIRD_X + 50, bird_y_2, 40, 30)
                    if bird2_rect.colliderect(laser_rect):
                        game_over = True
                if laser_timer >= LASER_FIRE_TIME:
                    laser_state = "idle"
                    laser_timer = 0
                    laser_y = None
        elif level == 7:
            # --- Level 7: Like level 6 but two lasers simultaneously ---
            # Laser 1 logic (targets player 1)
            if laser_state == "idle":
                laser_cooldown_timer += 1
                if laser_cooldown_timer >= LASER_COOLDOWN:
                    laser_state = "targeting"
                    laser_timer = 0
                    laser_y = int(bird_y_1 + 15)
                    laser_cooldown_timer = 0
            elif laser_state == "targeting":
                laser_timer += 1
                pygame.draw.line(screen, LASER_WARNING_COLOR, (LASER_X_START, laser_y), (LASER_X_END, laser_y), 2)
                if laser_timer >= LASER_TARGET_TIME:
                    laser_state = "firing"
                    laser_timer = 0
            elif laser_state == "firing":
                laser_timer += 1
                pygame.draw.line(screen, LASER_COLOR, (LASER_X_START, laser_y), (LASER_X_END, laser_y), LASER_THICKNESS)
                bird1_rect = pygame.Rect(BIRD_X, bird_y_1, 40, 30)
                laser_rect = pygame.Rect(LASER_X_START, laser_y - LASER_THICKNESS // 2, LASER_X_END, LASER_THICKNESS)
                if bird1_rect.colliderect(laser_rect):
                    game_over = True
                if game_mode_index == 1:
                    bird2_rect = pygame.Rect(BIRD_X + 50, bird_y_2, 40, 30)
                    if bird2_rect.colliderect(laser_rect):
                        game_over = True
                if laser_timer >= LASER_FIRE_TIME:
                    laser_state = "idle"
                    laser_timer = 0
                    laser_y = None

            # Laser 2 logic (targets player 2 if multiplayer, else random offset from player 1)
            if laser2_state == "idle":
                laser2_cooldown_timer += 1
                if laser2_cooldown_timer >= LASER_COOLDOWN:
                    laser2_state = "targeting"
                    laser2_timer = 0
                    if game_mode_index == 1:
                        laser2_y = int(bird_y_2 + 15)
                    else:
                        offset = random.randint(-60, 60)
                        laser2_y = max(0, min(HEIGHT, int(bird_y_1 + 15 + offset)))
                    laser2_cooldown_timer = 0
            elif laser2_state == "targeting":
                laser2_timer += 1
                pygame.draw.line(screen, LASER_WARNING_COLOR, (LASER_X_START, laser2_y), (LASER_X_END, laser2_y), 2)
                if laser2_timer >= LASER_TARGET_TIME:
                    laser2_state = "firing"
                    laser2_timer = 0
            elif laser2_state == "firing":
                laser2_timer += 1
                pygame.draw.line(screen, LASER_COLOR, (LASER_X_START, laser2_y), (LASER_X_END, laser2_y), LASER_THICKNESS)
                bird1_rect = pygame.Rect(BIRD_X, bird_y_1, 40, 30)
                laser2_rect = pygame.Rect(LASER_X_START, laser2_y - LASER_THICKNESS // 2, LASER_X_END, LASER_THICKNESS)
                if bird1_rect.colliderect(laser2_rect):
                    game_over = True
                if game_mode_index == 1:
                    bird2_rect = pygame.Rect(BIRD_X + 50, bird_y_2, 40, 30)
                    if bird2_rect.colliderect(laser2_rect):
                        game_over = True
                if laser2_timer >= LASER_FIRE_TIME:
                    laser2_state = "idle"
                    laser2_timer = 0
                    laser2_y = None
        # Pipe Movement & Shrinking Gap Animation
        for pipe in pipes:
            pipe[0] -= pipe_speed
            # Prevent gap from shrinking in level 10
            if isinstance(pipe[1], int) and pipe[2] and level not in (3, 10):  # is_shrinking, but not in level 3 or 10
                # Animate the gap
                pipe[3] += pipe[4]
                if pipe[3] <= SHRINKING_GAP_MIN or pipe[3] >= SHRINKING_GAP_MAX:
                    pipe[4] *= -1  # Reverse direction

        if pipes and pipes[-1][0] < WIDTH - 200:
            generate_pipe()

        # Draw Pipes
        for pipe in pipes:
            # For level 9 and 10, draw basic pipes (like level 1), but invisible for level 10 until last second
            if level == 9:
                gap = pipe[3]
                pygame.draw.rect(screen, BLACK, (pipe[0], 0, PIPE_WIDTH, pipe[1]))
                pygame.draw.rect(screen, current_pipe_color, (pipe[0] + 2, 2, PIPE_WIDTH - 4, pipe[1] - 2))
                pygame.draw.rect(screen, BLACK, (pipe[0], pipe[1] + gap, PIPE_WIDTH, HEIGHT))
                pygame.draw.rect(screen, current_pipe_color, (pipe[0] + 2, pipe[1] + gap + 2, PIPE_WIDTH - 4, HEIGHT - (pipe[1] + gap)))
            elif level == 10:
                # Level 10: pipes are invisible until last second, then fade in rapidly, and gap does not shrink
                pipe_distance = pipe[0] - BIRD_X
                fade_start = 120
                fade_end = 40
                if pipe_distance < fade_start:
                    if pipe_distance > fade_end:
                        alpha = int(255 * (1 - (pipe_distance - fade_end) / (fade_start - fade_end)))
                        alpha = max(40, min(alpha, 255))
                    else:
                        alpha = 255
                    pipe_surface = pygame.Surface((PIPE_WIDTH, HEIGHT), pygame.SRCALPHA)
                    # Top pipe
                    pygame.draw.rect(pipe_surface, (0, 0, 0, alpha), (0, 0, PIPE_WIDTH, pipe[1]))
                    pygame.draw.rect(pipe_surface, (255, 105, 180, alpha), (2, 2, PIPE_WIDTH - 4, pipe[1] - 2))
                    # Bottom pipe
                    gap = pipe[3]
                    pygame.draw.rect(pipe_surface, (0, 0, 0, alpha), (0, pipe[1] + gap, PIPE_WIDTH, HEIGHT - (pipe[1] + gap)))
                    pygame.draw.rect(pipe_surface, (255, 105, 180, alpha), (2, pipe[1] + gap + 2, PIPE_WIDTH - 4, HEIGHT - (pipe[1] + gap) - 2))
                    screen.blit(pipe_surface, (pipe[0], 0))
                # else: do not draw pipe at all (fully invisible)
            else:
                if level == 4 and isinstance(pipe[1], list):
                    # Double gap pipe
                    gap_positions = pipe[1]
                    real_gap_idx = pipe[2]
                    gap_size = pipe[3]
                    # Draw top pipe
                    pygame.draw.rect(screen, BLACK, (pipe[0], 0, PIPE_WIDTH, gap_positions[0]))
                    pygame.draw.rect(screen, current_pipe_color, (pipe[0] + 2, 2, PIPE_WIDTH - 4, gap_positions[0] - 2))
                    # Draw between gaps (middle pipe)
                    mid_y = gap_positions[0] + gap_size
                    pygame.draw.rect(screen, BLACK, (pipe[0], mid_y, PIPE_WIDTH, gap_positions[1] - mid_y))
                    pygame.draw.rect(screen, current_pipe_color, (pipe[0] + 2, mid_y + 2, PIPE_WIDTH - 4, gap_positions[1] - mid_y - 2))
                    # Draw bottom pipe
                    bot_y = gap_positions[1] + gap_size
                    pygame.draw.rect(screen, BLACK, (pipe[0], bot_y, PIPE_WIDTH, HEIGHT - bot_y))
                    pygame.draw.rect(screen, current_pipe_color, (pipe[0] + 2, bot_y + 2, PIPE_WIDTH - 4, HEIGHT - bot_y - 2))
                    # Subtle green marking for the real gap, now appears earlier for more reaction time
                    if abs(pipe[0] - BIRD_X) < 140:
                        mark_y = gap_positions[real_gap_idx]
                        pygame.draw.rect(screen, GREEN, (pipe[0], mark_y + gap_size//2 - 8, PIPE_WIDTH, 16), 0)
                elif level == 5:
                    # All pipes are invisible, smoothly fade in as they approach
                    pipe_distance = pipe[0] - BIRD_X
                    fade_start = 180  # distance where fade-in starts
                    fade_end = 30     # distance where pipe is fully visible
                    if pipe_distance < fade_start:
                        # Compute alpha smoothly between fade_start and fade_end
                        if pipe_distance > fade_end:
                            alpha = int(255 * (1 - (pipe_distance - fade_end) / (fade_start - fade_end)))
                            alpha = max(40, min(alpha, 200))
                        else:
                            alpha = 255
                        pipe_surface = pygame.Surface((PIPE_WIDTH, HEIGHT), pygame.SRCALPHA)
                        # Top pipe
                        pygame.draw.rect(pipe_surface, (0, 0, 0, alpha), (0, 0, PIPE_WIDTH, pipe[1]))
                        pygame.draw.rect(pipe_surface, current_pipe_color + (alpha,), (2, 2, PIPE_WIDTH - 4, pipe[1] - 2))
                        # Bottom pipe
                        gap = pipe[3]
                        pygame.draw.rect(pipe_surface, (0, 0, 0, alpha), (0, pipe[1] + gap, PIPE_WIDTH, HEIGHT - (pipe[1] + gap)))
                        pygame.draw.rect(pipe_surface, current_pipe_color + (alpha,), (2, pipe[1] + gap + 2, PIPE_WIDTH - 4, HEIGHT - (pipe[1] + gap) - 2))
                        screen.blit(pipe_surface, (pipe[0], 0))
                elif level == 8:
                    # Level 8: invisible + shrinking pipes
                    pipe_distance = pipe[0] - BIRD_X
                    fade_start = 180
                    fade_end = 30
                    if pipe_distance < fade_start:
                        if pipe_distance > fade_end:
                            alpha = int(255 * (1 - (pipe_distance - fade_end) / (fade_start - fade_end)))
                            alpha = max(40, min(alpha, 200))
                        else:
                            alpha = 255
                        pipe_surface = pygame.Surface((PIPE_WIDTH, HEIGHT), pygame.SRCALPHA)
                        # Top pipe (shrinking)
                        pygame.draw.rect(pipe_surface, (0, 0, 0, alpha), (0, 0, PIPE_WIDTH, pipe[1]))
                        pygame.draw.rect(pipe_surface, current_pipe_color + (alpha,), (2, 2, PIPE_WIDTH - 4, pipe[1] - 2))
                        # Bottom pipe (shrinking)
                        gap = pipe[3]
                        pygame.draw.rect(pipe_surface, (0, 0, 0, alpha), (0, pipe[1] + gap, PIPE_WIDTH, HEIGHT - (pipe[1] + gap)))
                        pygame.draw.rect(pipe_surface, current_pipe_color + (alpha,), (2, pipe[1] + gap + 2, PIPE_WIDTH - 4, HEIGHT - (pipe[1] + gap) - 2))
                        # Optional: yellow outline for shrinking gap (faint)
                        if pipe[2]:
                            pygame.draw.rect(pipe_surface, (255, 255, 0, min(alpha, 120)), (0, pipe[1] + gap//2 - 5, PIPE_WIDTH, 10), 2)
                        screen.blit(pipe_surface, (pipe[0], 0))
                else:
                    # Normal pipe drawing
                    gap = pipe[3]
                    pygame.draw.rect(screen, BLACK, (pipe[0], 0, PIPE_WIDTH, pipe[1]))
                    pygame.draw.rect(screen, current_pipe_color, (pipe[0] + 2, 2, PIPE_WIDTH - 4, pipe[1] - 2))
                    pygame.draw.rect(screen, BLACK, (pipe[0], pipe[1] + gap, PIPE_WIDTH, HEIGHT))
                    pygame.draw.rect(screen, current_pipe_color, (pipe[0] + 2, pipe[1] + gap + 2, PIPE_WIDTH - 4, HEIGHT - (pipe[1] + gap)))
                    # Optionally, visually indicate shrinking pipes
                    if pipe[2] and level != 3:
                        pygame.draw.rect(screen, YELLOW, (pipe[0], pipe[1] + gap//2 - 5, PIPE_WIDTH, 10), 2)

        # Collision Detection & Scoring
        for pipe in pipes:
            if level == 4 and isinstance(pipe[1], list):
                gap_positions = pipe[1]
                real_gap_idx = pipe[2]
                gap_size = pipe[3]
                # Player 1 collision
                if BIRD_X < pipe[0] + PIPE_WIDTH and BIRD_X + 40 > pipe[0]:
                    bird_rect = pygame.Rect(BIRD_X, bird_y_1, 40, 30)
                    # Check if in real gap
                    real_gap_top = gap_positions[real_gap_idx]
                    real_gap_rect = pygame.Rect(pipe[0], real_gap_top, PIPE_WIDTH, gap_size)
                    # Check if in decoy gap
                    decoy_gap_idx = 1 - real_gap_idx
                    decoy_gap_top = gap_positions[decoy_gap_idx]
                    decoy_gap_rect = pygame.Rect(pipe[0], decoy_gap_top, PIPE_WIDTH, gap_size)
                    if bird_rect.colliderect(decoy_gap_rect):
                        game_over = True  # Decoy gap = instant game over
                    elif not bird_rect.colliderect(real_gap_rect):
                        # If not in real gap or decoy gap, hit pipe
                        if not bird_rect.colliderect(decoy_gap_rect):
                            game_over = True
                # Player 2 collision (if multiplayer)
                if game_mode_index == 1 and BIRD_X + 50 < pipe[0] + PIPE_WIDTH and BIRD_X + 90 > pipe[0]:
                    bird_rect = pygame.Rect(BIRD_X + 50, bird_y_2, 40, 30)
                    real_gap_top = gap_positions[real_gap_idx]
                    real_gap_rect = pygame.Rect(pipe[0], real_gap_top, PIPE_WIDTH, gap_size)
                    decoy_gap_idx = 1 - real_gap_idx
                    decoy_gap_top = gap_positions[decoy_gap_idx]
                    decoy_gap_rect = pygame.Rect(pipe[0], decoy_gap_top, PIPE_WIDTH, gap_size)
                    if bird_rect.colliderect(decoy_gap_rect):
                        game_over = True
                    elif not bird_rect.colliderect(real_gap_rect):
                        if not bird_rect.colliderect(decoy_gap_rect):
                            game_over = True
                # Scoring
                if pipe[0] + PIPE_WIDTH < BIRD_X and pipe not in passed_pipes:
                    score_1 += 5
                    if game_mode_index == 1:
                        score_2 += 5
                    passed_pipes.append(pipe)
            else:
                # Normal collision detection
                gap = pipe[3]
                # Player 1 collision
                if BIRD_X < pipe[0] + PIPE_WIDTH and BIRD_X + 40 > pipe[0]:
                    if bird_y_1 < pipe[1] or bird_y_1 + 30 > pipe[1] + gap:
                        game_over = True  # Trigger game over when Player 1 hits a pipe
                # Player 2 collision (if multiplayer)
                if game_mode_index == 1 and BIRD_X + 50 < pipe[0] + PIPE_WIDTH and BIRD_X + 90 > pipe[0]:
                    if bird_y_2 < pipe[1] or bird_y_2 + 30 > pipe[1] + gap:
                        game_over = True  # Trigger game over when Player 2 hits a pipe
                # Scoring
                if pipe[0] + PIPE_WIDTH < BIRD_X and pipe not in passed_pipes:
                    score_1 += 5
                    if game_mode_index == 1:
                        score_2 += 5
                    passed_pipes.append(pipe)

            # After scoring, increment pipe counter for level 7 laser trigger
            if pipe[0] + PIPE_WIDTH < BIRD_X and pipe not in passed_pipes:
                if level == 7:
                    level7_pipes_since_laser += 1
                    if level7_pipes_since_laser >= 2 and not level7_laser_active:
                        level7_laser_active = True
                        level7_pipes_since_laser = 0

        # Level up check
        new_level = max(score_1, score_2) // 50
        if new_level > level and new_level <= 10:
            # Start fade transition for backgrounds and pipe colors
            if level < 3 and new_level == 3:
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img1
                fade_to_bg = background_img_desert
                fade_from_pipe_color = PINK
                fade_to_pipe_color = ORANGE
            elif level == 3 and new_level == 4:
                # Transition from desert to desert (no visual change, just LEVEL UP)
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img_desert
                fade_to_bg = background_img_desert
                fade_from_pipe_color = ORANGE
                fade_to_pipe_color = ORANGE
            elif level == 4 and new_level == 5:
                # Transition from desert to desert (no visual change, just LEVEL UP)
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img_desert
                fade_to_bg = background_img_desert
                fade_from_pipe_color = ORANGE
                fade_to_pipe_color = ORANGE
            elif level == 5 and new_level == 6:
                # Smooth transition from desert/orange to cyberpunk/purple
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img_desert
                fade_to_bg = background_img_cyberpunk
                fade_from_pipe_color = ORANGE
                fade_to_pipe_color = PURPLE
            elif level >= 3 and level < 6 and new_level == 6:
                # Also handle smooth transition if skipping from 3/4 to 6
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img_desert
                fade_to_bg = background_img_cyberpunk
                fade_from_pipe_color = ORANGE
                fade_to_pipe_color = PURPLE
            elif level == 8 and new_level == 9:
                # Smooth transition from cyberpunk/purple to underwater/blue
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img_cyberpunk
                fade_to_bg = background_img_underwater
                fade_from_pipe_color = PURPLE
                fade_to_pipe_color = (0, 128, 255)  # Blue
            elif level == 9:
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img_cyberpunk
                fade_to_bg = background_img_underwater
                fade_from_pipe_color = PURPLE
                fade_to_pipe_color = (0, 128, 255)
            elif level == 10:
                fade_transition = True
                fade_start_time = pygame.time.get_ticks()
                fade_from_bg = background_img_underwater
                fade_to_bg = background_img_underwater
                fade_from_pipe_color = (0, 128, 255)
                fade_to_pipe_color = (0, 128, 255)
            else:
                fade_from_pipe_color = None
                fade_to_pipe_color = None
            level = new_level
            level_up_display = True
            level_up_timer = pygame.time.get_ticks()

        # Show LEVEL UP message with larger font and black border
        if level_up_display and pygame.time.get_ticks() - level_up_timer < 3000:
            level_up_font_big = pygame.font.Font("upheavtt.ttf", 45)  # +5 size
            for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
                border_level_up = level_up_font_big.render("LEVEL UP", True, BLACK)
                screen.blit(border_level_up, (WIDTH // 2 - border_level_up.get_width() // 2 + dx, HEIGHT // 2 + dy))
            level_up_text = level_up_font_big.render("LEVEL UP", True, YELLOW)
            screen.blit(level_up_text, (WIDTH // 2 - level_up_text.get_width() // 2, HEIGHT // 2))

        # Display Scores, Level, and Player ID
        truncated_player_id = player_uid[:6]  # Truncate Player ID to 6 characters
        player_id_text = font.render(f"Player ID: {truncated_player_id}", True, WHITE)
        score_text = font.render(f"Score: {score_1}", True, WHITE)
        high_score_text = font.render(f"High Score: {high_score}", True, YELLOW)  # Yellow color for high score
        level_text = font.render(f"Level: {level}", True, WHITE)

        # Top-left corner: Player ID and Score (bold with black border)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_player_id = font.render(f"Player ID: {truncated_player_id}", True, BLACK)
            border_score = font.render(f"Score: {score_1}", True, BLACK)

            screen.blit(border_player_id, (10 + dx, 10 + dy))
            screen.blit(border_score, (10 + dx, 40 + dy))
        screen.blit(player_id_text, (10, 10))
        screen.blit(score_text, (10, 40))

        # Top-right corner: High Score and Level (bold with black border, high score yellow)
        for dx, dy in [(-2,0),(2,0),(0,-2),(0,2),(-2,-2),(2,-2),(-2,2),(2,2)]:
            border_high_score = font.render(f"High Score: {high_score}", True, BLACK)
            border_level = font.render(f"Level: {level}", True, BLACK)
            screen.blit(border_high_score, (WIDTH - border_high_score.get_width() - 10 + dx, 10 + dy))
            screen.blit(border_level, (WIDTH - border_level.get_width() - 10 + dx, 40 + dy))
        screen.blit(high_score_text, (WIDTH - high_score_text.get_width() - 10, 10))
        screen.blit(level_text, (WIDTH - level_text.get_width() - 10, 40))

    # Update Display
    pygame.display.update()
    clock.tick(30)
