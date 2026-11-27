name: Gerar cobrinha

on:
  schedule:
    - cron: "0 */12 * * *"   # atualiza a cada 12 horas
  workflow_dispatch:          # permite rodar manualmente
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Gerar SVGs da cobrinha
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg?color_snake=#CE5E8F&color_dots=#ebedf0,#f5c6dc,#e48db5,#ce5e8f,#9d3c8c
            dist/github-snake-dark.svg?palette=github-dark&color_snake=#CE5E8F&color_dots=#161b22,#4a1f3d,#7a2c63,#ce5e8f,#ff9ac8

      - name: Publicar na branch output
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
