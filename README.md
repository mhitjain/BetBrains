# 🧠 BetBrains

A blockchain-based quiz platform where users can test their knowledge and compete with others while earning tokens. Built for the EaseA Hackathon.

## 📋 Overview

BetBrains is a decentralized quiz application that combines education with gamification. Users can participate in quizzes across various subjects and topics, earning tokens for correct answers in individual mode or competing against others in competitive betting mode.

## ✨ Features

### 🎯 Quiz Modes

- **Individual Quiz Mode**: Practice your knowledge and earn tokens (1 token per correct answer)
- **Competition Quiz Mode**: Bet tokens against other players - winner takes all!

### 📚 Subject Areas

- **Mathematics**: Geometry, Statistics
- **Physics**: Thermodynamics, Newton's Laws of Motion (NLM)
- **Chemistry**: Organic Chemistry, Inorganic Chemistry

### 🔗 Web3 Integration

- Built on Moonbase Alpha testnet
- RainbowKit wallet integration
- Smart contract-based token rewards
- Secure and transparent betting mechanism

## 🛠️ Tech Stack

- **Frontend Framework**: Next.js 14
- **Language**: TypeScript
- **UI Library**: Material-UI (MUI)
- **Web3 Stack**: 
  - wagmi
  - viem
  - RainbowKit
  - ethers.js
- **Blockchain**: Moonbase Alpha (Moonbeam testnet)

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- MetaMask or compatible Web3 wallet

### Installation

1. Clone the repository
```bash
git clone https://github.com/mhitjain/BetBrains.git
cd BetBrains
```

2. Navigate to the UI directory
```bash
cd ui
```

3. Install dependencies
```bash
npm install
```

4. Configure your RainbowKit project ID in `src/wagmi.ts`
```typescript
export const config = getDefaultConfig({
  appName: 'BetBrains',
  projectId: 'YOUR_PROJECT_ID', // Replace with your project ID
  chains: [moonbaseAlpha],
  ssr: true,
});
```

5. Run the development server
```bash
npm run dev
```

6. Open [http://localhost:3000](http://localhost:3000) in your browser

## 📖 How to Use

1. **Connect Your Wallet**: Click on the wallet connect button in the navigation bar
2. **Select Subject & Topic**: Choose from available subjects and topics
3. **Choose Quiz Mode**: 
   - Individual Quiz: Practice and earn tokens
   - Competition Quiz: Set betting amount and compete with others
4. **Answer Questions**: Test your knowledge and earn rewards!

## 🏗️ Project Structure

```
BetBrains/
├── ui/
│   ├── public/
│   │   ├── data/           # Quiz questions and contract ABIs
│   │   └── images/         # Banner and UI images
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── models/         # TypeScript models
│   │   ├── pages/          # Next.js pages
│   │   └── styles/         # CSS styles
│   └── package.json
└── README.md
```

## 🔑 Key Components

- **NavBar**: Wallet connection and navigation
- **HeroBanner**: Landing page hero section
- **Game**: Main quiz game logic and subject/topic selection
- **QuizTypeSelector**: Choose between individual or competition mode
- **IndividualQuiz**: Solo quiz gameplay
- **CompetitionQuiz**: Competitive betting gameplay
- **GameTokenBalance**: Display user's token balance

## 🎮 Game Mechanics

### Individual Quiz
- Answer questions correctly to earn 1 token per question
- No risk - practice and accumulate tokens

### Competition Quiz
- Minimum bet: 5 tokens
- Match with another player
- Both players answer the same questions
- Winner takes all tokens from the bet pool
- Loser forfeits their bet amount

## 🌐 Smart Contract

The game uses smart contracts deployed on Moonbase Alpha for:
- Token management and distribution
- Secure betting and prize distribution
- Transaction transparency

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📄 License

This project was created for the EaseA Hackathon.

## 👨‍💻 Author

**Mohit Jain** - [GitHub](https://github.com/mhitjain)

## 🙏 Acknowledgments

- EaseA Hackathon organizers
- Moonbeam/Moonbase Alpha team
- RainbowKit team

---

Built with ❤️ for the EaseA Hackathon