# Telegram Mini App Wallet Integration

A secure, production-ready Telegram Mini App that integrates crypto wallet functionality with a game economy system. Users can connect TON and EVM wallets, view real-time balances, earn in-game rewards, and withdraw credits to their connected wallets.

## 🌟 Features

- **Multi-Chain Wallet Support**: Connect TON, Ethereum, BSC, and Polygon wallets
- **Real-Time Balance Display**: Fast balance fetching with Redis caching (<500ms)
- **Game Economy**: Earn in-game credits and withdraw to connected wallets
- **Secure Authentication**: Telegram Web App authentication with JWT sessions
- **Premium UI**: Modern dark mode design with glassmorphism and smooth animations
- **Production-Ready**: Simple Windows executable installer, rate limiting, comprehensive logging

## 🏗️ Architecture

### Backend (Node.js + Express)
- **Authentication**: Telegram Web App init data validation
- **Blockchain Services**: TON and EVM RPC integration with retry logic
- **Database**: SQLite for wallet connections and transactions
- **Caching**: Redis for balances and sessions
- **Security**: Rate limiting, input validation, audit logging

### Frontend (Telegram Mini App)
- **Framework**: Vanilla JavaScript with Telegram Web Apps SDK
- **UI**: Responsive design for mobile and desktop
- **Features**: Wallet connection, balance display, game economy, transaction history

## 📋 Prerequisites

### For Windows Executable (Recommended)
- Windows 10/11 (64-bit)
- Redis (bundled with installer or install separately)

### For Development
- Node.js 18+ and npm
- Redis 7+
- Telegram Bot Token (from [@BotFather](https://t.me/BotFather))

## 🚀 Quick Start

### Windows Executable Installer (No Docker Required!)

**Perfect for quick testing and simple deployments**

```cmd
# 1. Build the executable
build-exe.bat

# 2. Install the application
cd dist
install.bat

# 3. Launch from desktop shortcut or:
launcher.bat
```

**Access the app**: http://localhost:3000

**For detailed instructions**, see [INSTALLER_GUIDE.md](INSTALLER_GUIDE.md)

**Deploy to server** (74.208.192.59):
```cmd
deploy-server.bat
```

**Free Cloud Deployment**:
See [DEPLOY_FREE.md](DEPLOY_FREE.md) for deploying to Render/Railway.

---

### Development Setup (Optional)

If you want to run from source for development:

#### 1. Configure Environment

Edit `.env` with your settings:

```env
# Telegram Bot Configuration
TELEGRAM_BOT_TOKEN=your_bot_token_here

# JWT Secret (generate a strong random string)
JWT_SECRET=your_jwt_secret_here_change_in_production

# RPC Providers
TON_RPC_URL=https://toncenter.com/api/v2/jsonRPC
TON_API_KEY=your_ton_api_key

ETHEREUM_RPC_URL=https://mainnet.infura.io/v3/YOUR_INFURA_KEY
BSC_RPC_URL=https://bsc-dataseed.binance.org/
POLYGON_RPC_URL=https://polygon-rpc.com/
```

#### 2. Install Dependencies

```bash
cd backend
npm install
```

#### 3. Start Redis

```bash
# Windows
redis-server.exe

# Linux/Mac
redis-server
```

#### 4. Start Backend

```bash
cd backend
npm start
```

The application will be available at http://localhost:3000

## 📱 Setting Up Telegram Bot

1. Create a bot with [@BotFather](https://t.me/BotFather)
2. Get your bot token
3. Set up a Web App:
   ```
   /newapp
   Select your bot
   Enter app title
   Enter app description
   Upload app icon (512x512 PNG)
   Enter Web App URL: https://your-domain.com
   ```
4. Add the Web App to your bot menu:
   ```
   /mybots
   Select your bot
   Bot Settings → Menu Button → Configure menu button
   Enter button text: "Open Wallet"
   Enter Web App URL
   ```

## 🔐 Security Best Practices

### Never Store Private Keys
- ✅ Wallet addresses only
- ✅ All signing happens client-side
- ✅ No seed phrases or private keys

### Production Checklist
- [ ] Change JWT_SECRET to a strong random value
- [ ] Use HTTPS for all connections
- [ ] Set up proper CORS origins
- [ ] Enable Redis password authentication
- [ ] Set up log rotation
- [ ] Configure firewall rules
- [ ] Use environment-specific RPC endpoints
- [ ] Set up monitoring and alerts

## 📊 API Endpoints

### Authentication
- `POST /api/auth/telegram` - Authenticate with Telegram
- `GET /api/auth/verify` - Verify session
- `POST /api/auth/logout` - Logout

### Wallet Management
- `POST /api/wallet/connect` - Connect wallet
- `DELETE /api/wallet/disconnect` - Disconnect wallet
- `GET /api/wallet/list` - List connected wallets
- `GET /api/wallet/balance` - Get balances
- `POST /api/wallet/refresh` - Refresh balances

### Game Economy
- `GET /api/game/balance` - Get in-game balance
- `POST /api/game/reward` - Credit reward
- `POST /api/game/withdraw` - Initiate withdrawal
- `GET /api/game/transactions` - Transaction history
- `GET /api/game/stats` - User statistics

## 🧪 Testing

```bash
cd backend

# Run all tests
npm test

# Run integration tests
npm run test:integration

# Run with coverage
npm test -- --coverage
```

## 📦 Deployment

### Windows Executable Installer

**Best for**: Quick testing, Windows servers, simple deployments

```cmd
# Build
build-exe.bat

# Install locally
cd dist
install.bat

# Deploy to remote server
deploy-server.bat
```

**See**: [INSTALLER_GUIDE.md](INSTALLER_GUIDE.md) for complete instructions

### Production Configuration

Edit `.env` for production settings:

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=warn

# Use production RPC endpoints
ETHEREUM_RPC_URL=https://mainnet.infura.io/v3/YOUR_PRODUCTION_KEY

# Enable Redis password (if using external Redis)
REDIS_PASSWORD=your_secure_password

# Secure JWT secret
JWT_SECRET=generate_a_very_long_random_string_here
```

## 🔧 Configuration

### Rate Limits
- Authentication: 5 requests per 15 minutes
- Balance queries: 30 requests per minute
- Wallet connections: 10 requests per minute
- Game transactions: 20 requests per minute

### Cache TTL
- Balance cache: 60 seconds
- Session cache: 24 hours

### Performance Targets
- Initial balance load: <500ms (cached)
- Live balance refresh: <2 seconds
- API response time: <200ms (average)

## 🐛 Troubleshooting

### Backend won't start
- Check Redis is running: `redis-cli ping`
- Verify environment variables are set
- Check logs: `tail -f backend/logs/combined.log`

### Telegram authentication fails
- Verify TELEGRAM_BOT_TOKEN is correct
- Check bot is active
- Ensure init data is being sent from Telegram

### Balance not loading
- Check RPC endpoints are accessible
- Verify API keys are valid
- Check Redis cache: `redis-cli keys balance:*`

### Database errors
- Ensure data directory exists and is writable
- Check SQLite file permissions
- Run migrations: `node backend/database/index.js`

## 📝 License

MIT License - see LICENSE file for details

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📞 Support

For issues and questions:
- Open an issue on GitHub
- Check existing documentation
- Review API endpoint documentation

## 🔄 Changelog

### v1.0.0 (Initial Release)
- Multi-chain wallet support (TON, Ethereum, BSC, Polygon)
- Game economy with rewards and withdrawals
- Telegram authentication
- Redis caching
- Docker deployment
- Comprehensive API documentation
