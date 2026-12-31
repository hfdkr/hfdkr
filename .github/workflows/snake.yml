name: Generate Snake Animation

on:
  schedule:
    - cron: "0 */6 * * *" # every 6 hours
  workflow_dispatch: {}
  push:
    branches:
      - main

jobs:
  generate:
    permissions:
      contents: write
    runs-on: ubuntu-latest
    steps:
      - name: Generate the snake animation
        uses: Platane/snk@v3
        with:
          github_user_name: hfdkr
          outputs: |
            dist/github-contribution-grid-snake.svg?color_snake=#0b0c11&color_dots=#e7e6e0,#c3ccf7,#8ea3f2,#5872e8,#2d4fe0
            dist/github-contribution-grid-snake-dark.svg?color_snake=#f1f0eb&color_dots=#161922,#26315c,#3f529c,#6079d6,#7f9aff

      - name: Push snake animation to output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
