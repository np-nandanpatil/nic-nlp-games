Looking at the codebase compared to the existing README, I found several discrepancies and missing important information. Here's a corrected README:

# NIC's ML Nova - Round 1

An interactive web application featuring three NLP-related games designed for ML enthusiasts. Built as a competitive gaming platform with real-time progress tracking and Firebase integration.

## Games

1. **Emoji NLP**: Decode NLP/ML terms from emoji combinations (10 questions)
2. **Categorize That!**: Classify text snippets into Sentiment, Topic, or Intent categories (10 questions)  
3. **Word Morph**: Transform words one letter at a time with guided hints (5 puzzles)

## Features

- **User Registration**: Name, USN, and Mobile Number with duplicate USN detection
- **Progress Persistence**: Resume games from where you left off
- **Real-time Scoring**: Firebase-backed scoring system with time-based penalties
- **Admin Dashboard**: Live participant tracking with sortable leaderboards (`/crazyadmin`)
- **Completion Tracking**: Per-game completion status and final scores
- **Responsive Design**: Mobile-friendly interface using Tailwind CSS
- **Static Export Ready**: Configured for GitHub Pages deployment

## Tech Stack

- **Frontend**: Next.js 14 with TypeScript
- **Styling**: Tailwind CSS with custom color scheme
- **Icons**: Heroicons v2
- **Database**: Firebase Firestore
- **Authentication**: Firebase Auth
- **Deployment**: Static export for GitHub Pages
- **Build Tools**: PostCSS with autoprefixer and preset-env

## Getting Started

### Prerequisites
- Node.js 18+ 
- Firebase project with Firestore enabled

### Installation

1. Clone the repository:
```bash
git clone https://github.com/np-nandanpatil/nic-nlp-games.git
cd nic-nlp-games
```

2. Install dependencies:
```bash
npm install
```

3. Configure Firebase environment variables in `.env.local`:
```bash
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

4. Run the development server:
```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

For static export (GitHub Pages):
```bash
npm run build
```

## Project Structure

```
nic-nlp-games/
├── app/
│   ├── crazyadmin/           # Admin dashboard with real-time leaderboard
│   │   └── page.tsx
│   ├── games/
│   │   ├── categorize/       # Text categorization game
│   │   │   └── page.tsx
│   │   ├── completion/       # Game completion page
│   │   │   └── page.tsx
│   │   ├── emoji-nlp/        # Emoji decoding game
│   │   │   └── page.tsx
│   │   ├── word-morph/       # Word transformation game
│   │   │   └── page.tsx
│   │   └── page.tsx          # Games selection hub
│   ├── lib/
│   │   └── firebase/         # Firebase configuration & services
│   │       ├── config.ts
│   │       └── services.ts
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx              # Registration/login page
├── next.config.js            # Static export & GitHub Pages config
├── package.json
└── tailwind.config.js
```

## Game Mechanics

### Scoring System
- **Base Points**: Correct answers award points per game
- **Time Penalty**: 1 point deducted per 30 seconds of total game time
- **Progress Tracking**: Games can be resumed from interruption point

### Data Storage
- **Participants Collection**: User profiles with USN as unique identifier
- **Progress Tracking**: Current question number per game
- **Score History**: Individual game scores and cumulative totals
- **Timestamps**: Registration and last answer times for analytics

## Admin Features

Access the admin dashboard at `/crazyadmin` with credentials to view:
- Real-time participant leaderboard
- Sortable columns (name, USN, individual scores, total, time taken)
- Live updates as participants complete games
- Time-based scoring calculations

## Dependencies

### Production
- `next`: ^14.1.0 - React framework
- `react`: ^18.2.0 - UI library  
- `firebase`: ^11.6.0 - Backend services
- `@heroicons/react`: ^2.1.1 - Icon library
- `typescript`: ^5.3.3 - Type safety

### Development  
- `tailwindcss`: ^3.4.1 - CSS framework
- `postcss`: ^8.4.35 - CSS processing
- `autoprefixer`: ^10.4.17 - CSS vendor prefixes

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---
*Deployment configured for GitHub Pages with static export*