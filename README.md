# D.hyun Kim

> Wayve_dev. Born in 21th Century, DGIST EECS.

Personal hub for my side projects — **[dhk200426.github.io](https://dhk200426.github.io/)**

## Projects

- **[심야책방 / Midnight Books](https://simya-books.vercel.app/)** — 고른 만화들로 새로운 만화를 찾아보기 · Discover new manga based on your picks.
- **[그날의날씨 / Weather of the Day](https://skyofthatday.dhkim200426.workers.dev/)** — 그때 그 순간의 날씨 · The weather from that exact moment.
- **[Num-Duel.](https://dhk200426.github.io/numeral-duel/)** — 어떤 수가 더 클까? · Which number is bigger?

## How it works

Draw a digit from 0 to 9 on the canvas, and a 2D CNN recognizes it in real time — 20×20 input → Conv2D 8×(3×3) + ReLU → MaxPool 2×2 → Dense 24 + ReLU → Softmax 10. Each digit maps to one of the projects above. The MNIST weights are embedded in `index.html`, so the page runs without any external requests.
