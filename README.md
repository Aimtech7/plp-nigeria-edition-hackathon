# Mood Journal - AI-Powered Emotion Tracker

A beautiful, AI-powered mood tracking application that helps you understand your emotional patterns, celebrate growth, and nurture your wellbeing through intelligent journaling.

![Mood Journal](https://lovable.dev/opengraph-image-p98pqg.png)

## ✨ Features

- **🎯 Intelligent Mood Tracking** - Track emotions with AI-powered sentiment analysis
- **📝 Beautiful Journaling Interface** - Intuitive and calming design for daily reflection
- **📊 Emotional Insights** - Understand your patterns with visual mood analytics
- **🔒 Privacy-First** - Secure authentication and data protection with Supabase
- **🌙 Dark/Light Mode** - Adaptive theming for comfortable use anytime
- **📱 Responsive Design** - Works seamlessly across all devices
- **⚡ Fast Performance** - Optimized with Vite and modern web technologies

## 🚀 Tech Stack

- **Frontend**: React 18 + TypeScript + Vite
- **Styling**: Tailwind CSS with custom design system
- **UI Components**: Radix UI + shadcn/ui
- **Backend**: Supabase (Database + Authentication + Storage)
- **State Management**: TanStack Query
- **Routing**: React Router
- **Forms**: React Hook Form + Zod validation
- **Charts**: Recharts for mood analytics
- **Icons**: Lucide React

## 🏗️ Getting Started

### Prerequisites

- Node.js 18+ 
- npm or bun
- Supabase account

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd mood-journal
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   bun install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   VITE_SUPABASE_PROJECT_ID=your-project-id
   VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key
   VITE_SUPABASE_URL=your-project-url
   ```

4. **Start the development server**
   ```bash
   npm run dev
   # or
   bun dev
   ```

5. **Open your browser**
   
   Navigate to `http://localhost:8080`

## 🗄️ Database Setup

The app uses Supabase for backend services. You'll need to set up the following tables:

### Journal Entries
```sql
-- Create journal entries table
CREATE TABLE journal_entries (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users NOT NULL,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  mood TEXT NOT NULL,
  sentiment_score FLOAT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable RLS
ALTER TABLE journal_entries ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Users can view own entries" ON journal_entries
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can create own entries" ON journal_entries
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own entries" ON journal_entries
  FOR UPDATE USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own entries" ON journal_entries
  FOR DELETE USING (auth.uid() = user_id);
```

## 🎨 Design System

The app features a custom design system built with:

- **Color Palette**: Calming purples, soft sage greens, and gentle lavenders
- **Typography**: System fonts with careful hierarchy
- **Mood Colors**: Distinct colors for different emotional states
- **Gradients**: Subtle gradients for visual depth
- **Shadows**: Soft shadows with primary color tinting
- **Animations**: Smooth transitions with custom easing

## 📱 Components

### Core Components
- `JournalEntryForm` - Create and edit journal entries
- `MoodTracker` - Visual mood selection interface
- `EntryHistory` - List and manage previous entries
- `AuthDialog` - User authentication flows

### UI Components
- Complete shadcn/ui component library
- Custom themed variants for mood tracking
- Responsive design patterns

## 🚀 Deployment

### Vercel (Recommended)

1. **Connect to GitHub** (through Lovable interface)
2. **Deploy to Vercel**:
   - Sign in to Vercel
   - Click "New Project"
   - Import your GitHub repository
   - Add environment variables
   - Click "Deploy"

### Environment Variables for Production

```env
VITE_SUPABASE_PROJECT_ID=your-project-id
VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key
VITE_SUPABASE_URL=your-project-url
```

## 🔒 Security & Privacy

- **Row Level Security (RLS)** enabled on all tables
- **User authentication** via Supabase Auth
- **Data encryption** in transit and at rest
- **Privacy-first design** - your data stays yours

## 📈 Performance Optimizations

- **Render-blocking resources eliminated** - Critical CSS inlined
- **Code splitting** with React.lazy()
- **Image optimization** with proper loading strategies
- **Bundle optimization** with Vite
- **Lighthouse score optimization** for SEO and performance

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [Lovable](https://lovable.dev) - AI-powered web development
- UI components from [shadcn/ui](https://ui.shadcn.com/)
- Icons from [Lucide](https://lucide.dev/)
- Backend powered by [Supabase](https://supabase.com/)

---

**Made with ❤️ for better mental health and emotional wellbeing**