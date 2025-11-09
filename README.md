# Companion 🤝

> An AI-powered mental health support platform designed to provide personalized, empathetic, and accessible mental health support.

## 🌟 Mission

Companion aims to bridge the gap in mental health care accessibility by providing immediate, personalized support through AI technology. We're building a safe space where individuals can receive empathetic support tailored to their unique experiences, identities, and needs.

## ✨ Current Features

### 🔐 Authentication & Security
- Secure user authentication with Clerk
- JWT-based session management
- Protected routes and data privacy

### 🤖 Personalized AI Support
- **Context-Aware Conversations**: AI adapts communication style based on user interests and identities
- **Neurodivergent-Friendly**: Specialized support for ADHD, autism, and other neurodivergent needs
- **Identity-Aware**: Tailored support for LGBTQ+, veterans, and other communities
- **Real-time Streaming**: Natural, conversational responses via WebSocket

### 🆘 Crisis Detection & Safety
- **Real-Time Pattern Matching**: Automatically detects crisis indicators in conversations
- **Risk Assessment**: Multi-level risk evaluation (low, medium, high, critical)
- **Immediate Resources**: Context-aware crisis resources based on user identity
- **Professional Support Lines**: Integration with 988 Lifeline, Veterans Crisis Line, Trevor Project, and more
- **Non-Dismissive AI**: Stays present and supportive during crisis moments

### 💬 Chat Experience
- Persistent conversations with full history
- Dark mode support for comfortable extended use
- Real-time message streaming
- Crisis support banner with contextual resources

## 🛠️ Tech Stack

**Frontend:**
- React + TypeScript
- Tailwind CSS
- Socket.io Client
- Clerk Authentication

**Backend:**
- Node.js + Express
- Socket.io (WebSocket)
- Prisma ORM
- PostgreSQL
- Anthropic Claude API (Full custom AI in the works)

**Infrastructure:**
- Docker containerization
- PostgreSQL database
- RESTful API + WebSocket architecture

## 📊 Project Status

**Current Phase:** MVP Development ✅

### Completed ✅
- [x] Core authentication system
- [x] Real-time AI chat with streaming
- [x] Personalized AI system prompts
- [x] Crisis detection and intervention
- [x] Identity-based resource filtering
- [x] Dark mode UI
- [x] Conversation persistence

### In Progress 🚧
- [ ] Conversation management (create/rename/delete)
- [ ] User profile setup flow
- [ ] Mobile responsive design

### Planned 📋
- [ ] Mood tracking and analytics
- [ ] Conversation summaries
- [ ] Pattern recognition for mental health insights
- [ ] Enhanced crisis response workflows
- [ ] Professional referral system
- [ ] Community features (optional, with user consent)

## 🎯 Design Philosophy

**Safety First**: Crisis detection and appropriate resource provision are core features, not afterthoughts.

**Personalization**: Every user's mental health journey is unique. The AI adapts to individual communication preferences, interests, and identities.

**Non-Judgmental**: A safe space free from stigma, where users can express themselves authentically.

**Accessibility**: Available 24/7, reducing barriers to mental health support.

**Privacy-Focused**: User data is protected and conversations are private.

## 🔒 Privacy & Ethics

- All conversations are private and encrypted
- User data is never shared without explicit consent
- Crisis resources are provided while maintaining user autonomy
- AI is designed to support, not replace, professional mental health care
- Clear boundaries: Users are always informed they're talking to AI

## 📈 Vision

Companion is being built to provide immediate, empathetic support while connecting users with professional resources when needed. The goal is not to replace therapists or crisis counselors, but to provide a bridge—offering support in moments when professional help isn't immediately accessible.

## 🤝 Built For

- Individuals seeking mental health support
- People in crisis who need immediate resources
- Neurodivergent individuals who benefit from tailored communication
- LGBTQ+ individuals, veterans, and other communities with specific needs
- Anyone who wants a safe, non-judgmental space to talk

## 📝 Development Journey

This project is actively being developed with a focus on:
- User safety and well-being
- Ethical AI implementation
- Accessible mental health support
- Community-driven feature development

---

**Note**: Companion is a support tool and does not replace professional mental health services. If you're in crisis, please contact emergency services or a crisis hotline immediately.

**Crisis Resources:**
- **988 Suicide & Crisis Lifeline**: Call or text 988
- **Crisis Text Line**: Text HOME to 741741
- **Emergency**: Call 911 (US) or your local emergency number

---

*Built with care for those who need support* 💙
