# Tank Horizon

A multiplayer tank game for the browser, inspired by Tank Trouble. Two to four players share a room and fight on a randomly generated map.

Team graduation project (course PRO230) at FPT Polytechnic, built from March to July 2025.

## Features

- Create a room, join by room ID, or join an open room automatically
- Up to four players per room, plus a spectator mode
- Random maps on a 10 x 10 grid
- Power-ups and bombs during a match
- Remove a player from a room
- Match results and player ranking stored in SQL Server

## Tech

| Part | Used |
|---|---|
| Game client | Phaser, HTML, CSS, JavaScript |
| Game server | TypeScript, Express, Socket.IO |
| Database | SQL Server |
| Separate REST API (`OpenAPI/`) | Java, Maven |

## Run it locally

You need Node.js.

```bash
npm install
npm install --no-save typescript
npm run d
```

Then open http://localhost:8080.

The pages load without a database. To save scores, run SQL Server on `localhost:1433`, set the login in `src/server/dbconfig.ts`, and create the `Player`, `Matchs` and `MatchResult` tables. The repository does not include a script for these tables.

## My part

I worked on the web interface: page layout, styling, images and animation, and connecting the interface to the game. I also added the option to remove a player from a room. My commits are listed under [Nguyen Tien Thanh](https://github.com/Thanhit0903/Tank-Horizon/commits/main/?author=Thanhit0903).

## Team

Names as they appear in the commit history: Tran Hai Nam, Nguyen Tien Thanh, Quan Tran, Nguyen Tuan Tai, Long Hoang, alterGolden, Tucpmh, FoobAB.

This is my fork. The team's original repository is linked at the top of this page.

## License

[MIT](LICENSE)
