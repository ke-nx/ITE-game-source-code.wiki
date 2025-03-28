import pygame
import random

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
BLACK = (0, 0, 0)
RED = (255, 0, 0)  
YELLOW = (255, 255, 0)  
HIGHLIGHT = (255, 0, 0)  

# Create Game Window
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Flappy Bird Clone")

# Load Images
background_img1 = pygame.image.load("city.webp")  
background_img1 = pygame.transform.scale(background_img1, (WIDTH, HEIGHT))

background_img2 = pygame.image.load("day.jpg")  
background_img2 = pygame.transform.scale(background_img2, (WIDTH, HEIGHT))

level_up_bg = pygame.image.load("day.jpg")  

level_up_bg = pygame.transform.scale(level_up_bg, (WIDTH, HEIGHT))

bird_img = pygame.image.load("bird1.png")  
bird_img = pygame.transform.scale(bird_img, (40, 30))

# Fonts
font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", 20)  
title_font = pygame.font.Font("VCR_OSD_MONO_1.001.ttf", 30)  
level_up_font = pygame.font.Font("upheavtt.ttf", 40)  

game_over_font = pygame.font.Font("upheavtt.ttf", 50)  


# Difficulty options
difficulties = ["Easy", "Medium", "Hard"]
difficulty_index = 1  

# Difficulty selection screen
def select_difficulty():
    global difficulty_index

    selecting = True
    while selecting:
        screen.blit(level_up_bg, (0, 0))  

        title = title_font.render("Select Difficulty", True, WHITE)
        screen.blit(title, (WIDTH // 2 - 110, 100))

        # Display difficulty options
        for i, difficulty in enumerate(difficulties):
            color = HIGHLIGHT if i == difficulty_index else WHITE
            text = font.render(difficulty, True, color)
            screen.blit(text, (WIDTH // 2 - 50, 200 + i * 60))  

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

# Show difficulty selection
select_difficulty()

# Set game variables based on selected difficulty
if difficulty_index == 0:  #Easy Mode
    gravity = 0.6
    pipe_speed = 2
    pipe_gap = 180
elif difficulty_index == 1:  #Medium Mode
    gravity = 0.9
    pipe_speed = 3
    pipe_gap = 150
else:  #Hard Mode
    gravity = 1.2
    pipe_speed = 4
    pipe_gap = 120

# Game Variables
bird_y = HEIGHT // 2
bird_velocity = 0
pipes = []
score = 0
passed_pipes = []  
level = 0
level_up_timer = 0
level_up_display = False
game_over = False

# Function to Generate New Pipes
def generate_pipe():
    pipe_height = random.randint(100, 400)
    pipes.append([WIDTH, pipe_height]) 

# Function to Display Game Over message
def display_game_over():
    game_over_text = game_over_font.render("GAME OVER", True, RED)
    screen.blit(game_over_text, (WIDTH // 2 - game_over_text.get_width() // 2, HEIGHT // 2))
    # Display Try Again and Main Menu options
    try_again_text = font.render("Press ENTER to Try Again", True, WHITE)
    main_menu_text = font.render("Press ESC to go to Main Menu", True, WHITE)
    screen.blit(try_again_text, (WIDTH // 2 - try_again_text.get_width() // 2, HEIGHT // 2 + 60))
    screen.blit(main_menu_text, (WIDTH // 2 - main_menu_text.get_width() // 2, HEIGHT // 2 + 100))

# Main Game Loop
clock = pygame.time.Clock()
generate_pipe()  

while True:
    if game_over:
        display_game_over()
        pygame.display.update()

        # Handle input for "Try Again" or "Main Menu"
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_RETURN:  # Try again
                    # Reset variables
                    bird_y = HEIGHT // 2
                    bird_velocity = 0
                    pipes = []
                    score = 0
                    passed_pipes = []
                    level = 0
                    level_up_timer = 0
                    level_up_display = False
                    game_over = False
                    generate_pipe()  # Generate first pipe again
                if event.key == pygame.K_ESCAPE:  #Main Menu
                    select_difficulty()

    # Change background based on level
    if level < 3:
        screen.blit(background_img1, (0, 0))
    else:
        screen.blit(background_img2, (0, 0))

    # Event Handling
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            exit()
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_SPACE:
                bird_velocity = JUMP_STRENGTH  

    # Bird Movement
    bird_velocity += gravity
    bird_y += bird_velocity

    # Draw Bird
    screen.blit(bird_img, (BIRD_X, bird_y))

    # Pipe Movement
    for pipe in pipes:
        pipe[0] -= pipe_speed  

    # Generate new pipes if needed
    if pipes and pipes[-1][0] < WIDTH - 200:
        generate_pipe()  

    # Draw Pipes with Pink color and Black border
    for pipe in pipes:
        pygame.draw.rect(screen, BLACK, (pipe[0], 0, PIPE_WIDTH, pipe[1]))  
        pygame.draw.rect(screen, PINK, (pipe[0] + 2, 2, PIPE_WIDTH - 4, pipe[1] - 2))  
        pygame.draw.rect(screen, BLACK, (pipe[0], pipe[1] + pipe_gap, PIPE_WIDTH, HEIGHT))  
        pygame.draw.rect(screen, PINK, (pipe[0] + 2, pipe[1] + pipe_gap + 2, PIPE_WIDTH - 4, HEIGHT - (pipe[1] + pipe_gap))) 

    # Collision Detection & Scoring
    for pipe in pipes:
        if BIRD_X < pipe[0] + PIPE_WIDTH and BIRD_X + 40 > pipe[0]:
            if bird_y < pipe[1] or bird_y + 30 > pipe[1] + pipe_gap:
                game_over = True  # End the game on collision

        # Increase score when passing a pipe
        if pipe[0] + PIPE_WIDTH < BIRD_X and pipe not in passed_pipes:
            score += 5  # Increase by 5 points instead of 1
            passed_pipes.append(pipe)

    # Remove Off-Screen Pipes
    pipes = [pipe for pipe in pipes if pipe[0] > -PIPE_WIDTH]

    # Level up check
    new_level = score // 50
    if new_level > level and new_level <= 10:
        level = new_level
        level_up_display = True
        level_up_timer = pygame.time.get_ticks()  

    if pygame.time.get_ticks() - level_up_timer < 3000:  
        level_up_text = level_up_font.render("LEVEL UP", True, YELLOW)
        screen.blit(level_up_text, (WIDTH // 2 - level_up_text.get_width() // 2, HEIGHT // 2))

    # Display Score and Level
    score_text = font.render(f"Score: {score}", True, WHITE)
    screen.blit(score_text, (10, 10))

    level_text = font.render(f"Level: {level}", True, WHITE)
    screen.blit(level_text, (WIDTH - 100, 10))

    # Update Display
    pygame.display.update()
    clock.tick(30)
