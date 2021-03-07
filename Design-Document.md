# Introduction

This application is a clone of the popular boardgame [Codenames](https://en.wikipedia.org/wiki/Codenames_(board_game)).

# Scope

This application allows users to create rooms for their game session that can be shared with other users via a randomly generated URL. Users can configure their game settings by choosing the number of code words and by setting a theme for the code words selected.

# System Design

## Front-end

The front-end of this application is built using [React](https://reactjs.org/), [Redux](https://redux.js.org/), and [TypeScript](https://www.typescriptlang.org/).

### Pages

* `Home`

This is the main page of the application. Here, users will be able to generate game sessions and URLs to share with other users.

* `Lobby`

This is where the game session will be set up. Users will be able to access this lobby page via a randomized URL created from the `Home` page. Users will be able to select which team they wish join. They will also be able to select the size of the game board (e.g. `5x5` or `3x4`) and a theme for the code words.

* `Game`

This is the main game screen where all of the code words will be displayed. The users will take turns playing the game and use a button to end their current turn. The scores for both teams will also be displayed here. After the game has ended, users will be able to return to the `Home` page or restart the game session by going back to the `Lobby` page.

## Back-end

The back-end of this application is built using [Express](https://expressjs.com/) and [Node.js](https://nodejs.org/).

### Routes

* `insert-database-query-here`: insert-database-query-explanation-here

## Database

This application uses [PostreSQL](https://www.postgresql.org/) for data storage and [Sequelize](https://sequelize.org/) for object-relational mapping.

### Tables

* `Words`

| key? | word  |
| ---- | ----- |
| 1    | apple |
| 2    | house |

# Limitations

Currently, all users are anonymous and there is no way for them to create an account that persists across game sessions.