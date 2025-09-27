# FIFA Player Cards React

## Overview
This project demonstrates building FIFA player cards using React components, props, mapping, and React Bootstrap styling.

## Instructions

### Setup
1. Create a project using create-react-app
```bash
npx create-react-app fifa-player-cards-react
cd fifa-player-cards-react
```

2. Install react-bootstrap
```bash
npm install react-bootstrap bootstrap
```

### Project Structure
```
src/
├── App.js
├── data/
│   └── players.js
├── components/
│   ├── Player.js
│   └── PlayersList.js
└── index.js
```

### Implementation Steps

1. **Create players.js** in `src/data/` folder
   - Array of JSON objects containing player details
   - At least four players with attributes: name, team, nationality, jerseyNumber, age, imageUrl
   - Be creative with player choices

2. **Create Player.js** component in `src/components/`
   - Render a react-bootstrap card
   - Display all player attributes
   - Use destructuring for component props
   - Define default props for each attribute
   - Apply inline styling

3. **Create PlayersList.js** component in `src/components/`
   - Import Player component and players data
   - Map through players array to display all players
   - Pass props to Player component (consider using spread operator)

4. **Update App.js**
   - Import and render PlayersList component as root component

### Features
- ✅ FIFA player cards with complete player information
- ✅ React Bootstrap card styling
- ✅ Props destructuring and default props
- ✅ Array mapping to display multiple players
- ✅ Inline styling for custom appearance
- ✅ Modular component architecture

### Player Attributes
Each player object should contain:
- **name**: Player's full name
- **team**: Current team/club
- **nationality**: Player's country
- **jerseyNumber**: Jersey number
- **age**: Player's age
- **imageUrl**: URL to player's image

### Running the Project
```bash
npm start
```

The application will run on `http://localhost:3000`

### Key Concepts Demonstrated
- React functional components
- Props and prop destructuring
- Default props
- Array mapping with .map()
- React Bootstrap integration
- Inline styling
- Component composition
