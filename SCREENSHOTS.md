# Screenshot guide: Week 4 Day 3 Challenge 2 (Docker Hub exploration)

**How:** press `Cmd + Shift + 4`, then `Spacebar`, and click the window. Save each file into [`screenshots/`](screenshots/) with the name below, then push:

```bash
cd ~/Desktop/week-4-day-3-challenge-2 && git add screenshots && git commit -m "Add screenshots" && git push
```

`test-nginx` and `test-db` are still running for these screenshots. If Docker was restarted, run `docker start test-nginx test-db`.

| # | File name | Where to go / what to run | What must be visible |
|---|---|---|---|
| 1 | `01_nginx_official_page.png` | [hub.docker.com/_/nginx](https://hub.docker.com/_/nginx) | Blue **Docker Official Image** badge and the pull count |
| 2 | `02_nginx_tags.png` | Same page → **Tags** tab, search `alpine` | Tags such as `alpine` and `1.27-alpine` with their sizes |
| 3 | `03_hello_from_docker_browser.png` | Open [http://localhost:8080](http://localhost:8080) in Chrome | "Hello from Docker!" page with `localhost:8080` in the address bar |
| 4 | `04_postgres_container.png` | Terminal: `docker exec -it test-db psql -U postgres -d testdb -c "SELECT * FROM test;"` | Row `1 | Docker is cool!` |
| 5 | `05_docker_images_sizes.png` | Terminal: `docker images` | nginx:alpine vs postgres:15-alpine vs your images, with sizes |
| 6 | `06_my_dockerhub_repo.png` | [hub.docker.com](https://hub.docker.com) → My Hub → `voice-generator-backend` | Your repository, tag `v1`, pull count |
| 7 | `07_docker_search.png` | Terminal: `docker search --limit 5 redis` | NAME / STARS / **OFFICIAL [OK]** columns |
| 8 | `08_docker_history.png` | Terminal: `docker history cjphillips/voice-generator-backend:local` | Layers and their sizes |
| 9 | `09_node_docs.png` | [hub.docker.com/_/node](https://hub.docker.com/_/node), scroll to **How to use this image** | The usage section of the docs |

When you're done: `docker rm -f test-nginx test-db`
