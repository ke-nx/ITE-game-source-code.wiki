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
GREEN = (0, 255, 0)
BLACK = (0, 0, 0)
HIGHLIGHT = (255, 0, 0)  

# Create Game Window
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Flappy Bird Clone")

# Load Images
background_img1 = pygame.image.load("pixel.jpg")  
background_img1 = pygame.transform.scale(background_img1, (WIDTH, HEIGHT))

background_img2 = pygame.image.load("purple.png")  
background_img2 = pygame.transform.scale(background_img2, (WIDTH, HEIGHT))

difficulty_bg = pygame.image.load("pixel.jpg")  
difficulty_bg = pygame.transform.scale(difficulty_bg, (WIDTH, HEIGHT))

bird_img = pygame.image.load("Flappy-Bird-Transparent-PNG.png")  
bird_img = pygame.transform.scale(bird_img, (40, 30))

shield_img = pygame.image.load("power-up.png")  
shield_img = pygame.transform.scale(shield_img, (50, 50))

powerup_img = pygame.image.load("shield.jpeg")  
powerup_img = pygame.transform.scale(powerup_img, (20, 20))

# Fonts
font = pygame.font.Font("Daydream.ttf", 20)  
title_font = pygame.font.Font("Daydream.ttf", 30)  

# Difficulty options
difficulties = ["Easy", "Medium", "Hard"]
difficulty_index = 1  # Default to Medium

# Difficulty selection screen
def select_difficulty():
    global difficulty_index

    selecting = True
    while selecting:
        screen.blit(difficulty_bg, (0, 0))  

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
if difficulty_index == 0:  # Easy Mode
    gravity = 0.6
    pipe_speed = 2
    pipe_gap = 180
elif difficulty_index == 1:  # Medium Mode
    gravity = 0.9
    pipe_speed = 3
    pipe_gap = 150
else:  # Hard Mode
    gravity = 1.2
    pipe_speed = 4
    pipe_gap = 120

# Game Variables
bird_y = HEIGHT // 2
bird_velocity = 0
pipes = []
score = 0
shield_active = False
shield_timer = 0
powerup = None  
passed_pipes = []  

running = True

# Function to Generate New Pipes
def generate_pipe():
    pipe_height = random.randint(100, 400)
    pipes.append([WIDTH, pipe_height]) 

# Function to Spawn Shield Power-Up
def spawn_powerup():
    global powerup
    if random.randint(1, 100) < 10:  
        powerup = (WIDTH, random.randint(100, 500))

# Main Game Loop
clock = pygame.time.Clock()
generate_pipe()  

while running:
    # Change background based on score
    if score < 100:
        screen.blit(background_img1, (0, 0))
    else:
        screen.blit(background_img2, (0, 0))

    # Event Handling
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_SPACE:
                bird_velocity = JUMP_STRENGTH  

    # Bird Movement
    bird_velocity += gravity
    bird_y += bird_velocity

    # Draw Bird
    screen.blit(bird_img, (BIRD_X, bird_y))

    # Draw Shield if Active
    if shield_active:
        screen.blit(shield_img, (BIRD_X - 5, bird_y - 5))  

    # Pipe Movement
    for pipe in pipes:
        pipe[0] -= pipe_speed  

    # Generate new pipes if needed
    if pipes and pipes[-1][0] < WIDTH - 200:
        generate_pipe()
        spawn_powerup()  

    # Draw Pipes
    for pipe in pipes:
        pygame.draw.rect(screen, GREEN, (pipe[0], 0, PIPE_WIDTH, pipe[1]))  
        pygame.draw.rect(screen, GREEN, (pipe[0], pipe[1] + pipe_gap, PIPE_WIDTH, HEIGHT))  

    # Move and Draw Power-Up
    if powerup:
        powerup = (powerup[0] - pipe_speed, powerup[1])
        screen.blit(powerup_img, powerup)

        # Check if Bird Collects Power-Up
        if BIRD_X < powerup[0] < BIRD_X + 40 and bird_y < powerup[1] < bird_y + 30:
            shield_active = True
            shield_timer = 300  
            powerup = None  

    # Collision Detection & Scoring
    for pipe in pipes:
        if BIRD_X < pipe[0] + PIPE_WIDTH and BIRD_X + 40 > pipe[0]:
            if bird_y < pipe[1] or bird_y + 30 > pipe[1] + pipe_gap:
                if shield_active:
                    shield_active = False  
                else:
                    running = False  

        # Increase score when passing a pipe
        if pipe[0] + PIPE_WIDTH < BIRD_X and pipe not in passed_pipes:
            score += 1
            passed_pipes.append(pipe)

    # Remove Off-Screen Pipes
    pipes = [pipe for pipe in pipes if pipe[0] > -PIPE_WIDTH]

    # Shield Timer Countdown
    if shield_active:
        shield_timer -= 1
        if shield_timer <= 0:
            shield_active = False

    # Display Score
    score_text = font.render(f"Score: {score}", True, WHITE)
    screen.blit(score_text, (10, 10))

    # Update Display
    pygame.display.update()
    clock.tick(30)

pygame.quit()
