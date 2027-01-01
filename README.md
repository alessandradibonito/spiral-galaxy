# spiral-galaxy
A Python generative art project that uses Turtle Graphics, mathematical functions and colour manipulation to create a luminous spiral galaxy.
The result is a star-filled galaxy with colourful spiral arms, a luminous central core and scattered cosmic dust.
## Preview
![Spiral Galaxy](images/galaxy.png)

## Built With

- **Python** – Core programming language.
- **Turtle Graphics** – Drawing and visual rendering.
- **Math** – Trigonometric functions, angles and coordinate transformations.
- **Colorsys** – HSV-to-RGB colour conversion.
- **Random** – Procedural distribution and variation of stars and particles.

## Features
- Spiral galaxy structure generated through mathematical calculations.
- Four rotating spiral arms with randomly distributed particles.
- Colour gradients created using HSV colour manipulation.
- Central luminous core with additional white sparkles.
- Background stars and cosmic dust for depth and atmosphere.
- Reproducible output using a fixed random seed.

## ⚙️ How It Works

The illustration is generated through several drawing functions:

| Function | Purpose |
|---|---|
| `stars()` | Creates the background star field. |
| `dust()` | Distributes cosmic dust around the galaxy. |
| `arms()` | Generates the four spiral arms. |
| `core()` | Creates the bright central region. |
| `sparkle()` | Adds luminous particles throughout the galaxy. |
| `place()` | Applies coordinate transformations to create the tilted perspective. |
| `glow()` | Converts HSV colour values into RGB colours. |

Random distributions, trigonometric calculations and coordinate transformations work together to create the galaxy's overall structure.

## Getting Started

### Requirements

- Python 3.x
- Tkinter (usually included with standard Python installations)

### Run the project

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/spiral-galaxy.git
   ```

2. Navigate to the project folder:

   ```bash
   cd spiral-galaxy
   ```

3. Run the Python script:

   ```bash
   python galaxy.py
   ```

A new window will open displaying the generated galaxy.

## What I Learned

This project was an opportunity to explore the creative side of Python programming, experimenting with:
- Procedural and generative art.
- Mathematical modelling and trigonometry.
- Random distributions and reproducibility.
- Colour spaces and RGB/HSV conversion.
- Turtle Graphics and coordinate manipulation.

It was also a fun way to explore how programming and mathematics can come together to create visual compositions.
