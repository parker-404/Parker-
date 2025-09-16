parker-travel/
├── apps/
│   ├── web/                 # تطبيق Next.js
│   │   ├── components/      # مكونات React
│   │   ├── pages/          # صفحات التطبيق
│   │   ├── public/         # ملفات ثابتة
│   │   ├── styles/         # أنماط CSS
│   │   └── utils/          # أدوات مساعدة
│   └── api/                # خادم Express (اختياري)
├── scripts/                # نصوص التهيئة
├── tests/                  # الاختبارات
├── docker-compose.yml      # تكوين Docker
└── README.md              # توثيق المشروع
{
  "name": "parker-travel",
  "version": "1.0.0",
  "description": "Parker Travel - شركة سياحة وسفر",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "jest",
    "test:watch": "jest --watch"
  },
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "tailwindcss": "^3.3.0",
    "@supabase/supabase-js": "^2.0.0",
    "jsonwebtoken": "^9.0.0",
    "nodemailer": "^6.9.0",
    "bcryptjs": "^2.4.3",
    "speakeasy": "^2.0.0",
    "qrcode": "^1.5.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/react": "^18.0.0",
    "@types/react-dom": "^18.0.0",
    "@types/bcryptjs": "^2.4.2",
    "@types/jsonwebtoken": "^9.0.0",
    "@types/nodemailer": "^6.4.8",
    "@types/qrcode": "^1.5.0",
    "autoprefixer": "^10.4.14",
    "eslint": "^8.0.0",
    "eslint-config-next": "^14.0.0",
    "jest": "^29.0.0",
    "postcss": "^8.4.24",
    "typescript": "^5.0.0"
  }
}
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    serverComponentsExternalPackages: ['@supabase/supabase-js'],
  },
  images: {
    domains: ['images.unsplash.com', 'i.ibb.co'],
  },
  // دعم اللغة العربية
  i18n: {
    locales: ['ar'],
    defaultLocale: 'ar',
  },
}

module.exports = nextConfig
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        gold: {
          light: '#D4AF37',
          DEFAULT: '#BF9B30',
          dark: '#AA8229'
        },
        black: {
          DEFAULT: '#000000',
          light: '#1A1A1A'
        }
      },
      fontFamily: {
        'tajawal': ['Tajawal', 'sans-serif']
      }
    },
  },
  plugins: [],
  rtl: true,
}
# قاعدة البيانات
DATABASE_URL="postgresql://username:password@localhost:5432/parkertravel"

# Supabase
NEXT_PUBLIC_SUPABASE_URL="https://your-project.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="your-anon-key"

# البريد الإلكتروني
SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-password"

# الموقع
NEXT_PUBLIC_SITE_URL="http://localhost:3000"

# JWT
JWT_SECRET="your-jwt-secret"

# الذكاء الاصطناعي
AI_PROVIDER="local"
HF_API_KEY="your-huggingface-key"
OPENAI_API_KEY="your-openai-key"

# Twilio (للتطوير المستقبلي)
# TWILIO_ACCOUNT_SID="your-twilio-account-sid"
# TWILIO_AUTH_TOKEN="your-twilio-auth-token"
# TWILIO_PHONE_NUMBER="your-twilio-phone-number"
import Head from 'next/head'
import Header from '../components/Header'
import Hero from '../components/Hero'
import Services from '../components/Services'
import RequestService from '../components/RequestService'
import FAQ from '../components/FAQ'
import JoinTeam from '../components/JoinTeam'
import Reviews from '../components/Reviews'
import Contact from '../components/Contact'
import Footer from '../components/Footer'

export default function Home() {
  return (
    <div className="font-tajawal bg-black-light text-white min-h-screen">
      <Head>
        <title>Parker Travel - شركة سياحة وسفر</title>
        <meta name="description" content="اكتشف العالم مع Parker Travel - خدمات سياحية وسفر مميزة بأسعار تنافسية" />
        <link rel="icon" href="/favicon.ico" />
        <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700&display=swap" rel="stylesheet" />
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
      </Head>

      <Header />
      <main>
        <Hero />
        <Services />
        <RequestService />
        <FAQ />
        <JoinTeam />
        <Reviews />
        <Contact />
      </main>
      <Footer />
    </div>
  )
}
import { useState, useEffect } from 'react'
import Link from 'next/link'
import { useAuth } from '../utils/AuthContext'

export default function Header() {
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false)
  const { user, logout } = useAuth()

  return (
    <header className="bg-black fixed w-full z-50 shadow-lg">
      <div className="container mx-auto px-4 py-3">
        <div className="flex justify-between items-center">
          <div className="flex items-center">
            <Link href="/" className="flex items-center">
              <img 
                src="https://i.ibb.co/RkWQ0Vx3/freepik-950fa198-9783-4747-9d5c-44b923ad526b.png" 
                alt="Parker Travel Logo" 
                className="w-10 h-10 md:w-12 md:h-12 rounded-full object-cover"
              />
              <h1 className="text-xl md:text-2xl font-bold text-gold mr-3">Parker Travel</h1>
            </Link>
          </div>

          <nav className="hidden md:flex space-x-8">
            <Link href="#home" className="hover:text-gold transition">الرئيسية</Link>
            <Link href="#services" className="hover:text-gold transition">خدماتنا</Link>
            <Link href="#request" className="hover:text-gold transition">طلب خدمة</Link>
            <Link href="#join" className="hover:text-gold transition">انضم للفريق</Link>
            <Link href="#faq" className="hover:text-gold transition">الدعم</Link>
            <Link href="#reviews" className="hover:text-gold transition">التعليقات</Link>
            <Link href="#contact" className="hover:text-gold transition">تواصل معنا</Link>
          </nav>
          
          <div className="flex items-center space-x-4 relative">
            {user ? (
              <div className="flex items-center space-x-2">
                <span className="text-white">مرحباً، {user.name}</span>
                <button 
                  onClick={logout}
                  className="bg-gold text-black px-4 py-2 rounded-md font-medium hover:bg-gold-dark transition"
                >
                  تسجيل خروج
                </button>
              </div>
            ) : (
              <div className="flex space-x-2">
                <Link 
                  href="/login" 
                  className="bg-gold text-black px-4 py-2 rounded-md font-medium hover:bg-gold-dark transition"
                >
                  تسجيل دخول
                </Link>
                <Link 
                  href="/register" 
                  className="bg-transparent border border-gold text-gold px-4 py-2 rounded-md font-medium hover:bg-gold hover:text-black transition"
                >
                  إنشاء حساب
                </Link>
              </div>
            )}
            
            <button 
              onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
              className="md:hidden text-gold"
            >
              <i className={`fas ${mobileMenuOpen ? 'fa-times' : 'fa-bars'} text-xl`}></i>
            </button>
          </div>
        </div>
      </div>

      {/* Mobile Menu */}
      {mobileMenuOpen && (
        <div className="md:hidden fixed inset-0 bg-black z-40 pt-20 px-4">
          <div className="flex flex-col space-y-6 text-center">
            <Link href="#home" className="text-xl hover:text-gold transition">الرئيسية</Link>
            <Link href="#services" className="text-xl hover:text-gold transition">خدماتنا</Link>
            <Link href="#request" className="text-xl hover:text-gold transition">طلب خدمة</Link>
            <Link href="#join" className="text-xl hover:text-gold transition">انضم للفريق</Link>
            <Link href="#faq" className="text-xl hover:text-gold transition">الدعم</Link>
            <Link href="#reviews" className="text-xl hover:text-gold transition">التعليقات</Link>
            <Link href="#contact" className="text-xl hover:text-gold transition">تواصل معنا</Link>
            
            {user ? (
              <div className="flex flex-col space-y-4">
                <span className="text-white text-xl">مرحباً، {user.name}</span>
                <button 
                  onClick={logout}
                  className="text-xl bg-gold text-black px-4 py-2 rounded-md font-medium"
                >
                  تسجيل خروج
                </button>
              </div>
            ) : (
              <div className="flex flex-col space-y-4">
                <Link 
                  href="/login" 
                  className="text-xl bg-gold text-black px-4 py-2 rounded-md font-medium"
                >
                  تسجيل دخول
                </Link>
                <Link 
                  href="/register" 
                  className="text-xl bg-transparent border border-gold text-gold px-4 py-2 rounded-md font-medium"
                >
                  إنشاء حساب
                </Link>
              </div>
            )}
          </div>
        </div>
      )}
    </header>
  )
}
import { createContext, useContext, useEffect, useState } from 'react'
import { supabase } from './supabaseClient'

const AuthContext = createContext({})

export const useAuth = () => useContext(AuthContext)

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    // التحقق من حالة تسجيل الدخول عند تحميل المكون
    const getSession = async () => {
      const { data: { session } } = await supabase.auth.getSession()
      setUser(session?.user ?? null)
      setLoading(false)
    }

    getSession()

    // الاستماع لتغيرات حالة المصادقة
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      async (event, session) => {
        setUser(session?.user ?? null)
        setLoading(false)
      }
    )

    return () => subscription.unsubscribe()
  }, [])

  const login = async (email, password) => {
    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password,
    })
    return { data, error }
  }

  const loginWithOTP = async (email) => {
    const { data, error } = await supabase.auth.signInWithOtp({
      email,
      options: {
        emailRedirectTo: `${window.location.origin}/auth/callback`,
      },
    })
    return { data, error }
  }

  const register = async (email, password, metadata = {}) => {
    const { data, error } = await supabase.auth.signUp({
      email,
      password,
      options: {
        data: metadata,
        emailRedirectTo: `${window.location.origin}/auth/callback`,
      },
    })
    return { data, error }
  }

  const logout = async () => {
    const { error } = await supabase.auth.signOut()
    if (!error) setUser(null)
    return { error }
  }

  const value = {
    user,
    login,
    loginWithOTP,
    register,
    logout,
    loading,
  }

  return (
    <AuthContext.Provider value={value}>
      {!loading && children}
    </AuthContext.Provider>
  )
}
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
import { useState } from 'react'
import Head from 'next/head'
import Link from 'next/link'
import { useAuth } from '../utils/AuthContext'
import { useRouter } from 'next/router'

export default function Login() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [otpSent, setOtpSent] = useState(false)
  const [otp, setOtp] = useState('')
  const [isLoading, setIsLoading] = useState(false)
  const [error, setError] = useState('')
  const [method, setMethod] = useState('password') // 'password' or 'otp'

  const { login, loginWithOTP } = useAuth()
  const router = useRouter()

  const handlePasswordLogin = async (e) => {
    e.preventDefault()
    setIsLoading(true)
    setError('')

    try {
      const { error } = await login(email, password)
      if (error) throw error
      router.push('/profile')
    } catch (error) {
      setError(error.message)
    } finally {
      setIsLoading(false)
    }
  }

  const handleOtpRequest = async (e) => {
    e.preventDefault()
    setIsLoading(true)
    setError('')

    try {
      const { error } = await loginWithOTP(email)
      if (error) throw error
      setOtpSent(true)
    } catch (error) {
      setError(error.message)
    } finally {
      setIsLoading(false)
    }
  }

  return (
    <div className="min-h-screen bg-black-light flex items-center justify-center py-12 px-4 sm:px-6 lg:px-8">
      <Head>
        <title>تسجيل الدخول - Parker Travel</title>
      </Head>

      <div className="max-w-md w-full space-y-8 bg-black p-8 rounded-lg shadow-lg">
        <div>
          <div className="flex justify-center">
            <img 
              src="https://i.ibb.co/RkWQ0Vx3/freepik-950fa198-9783-4747-9d5c-44b923ad526b.png" 
              alt="Parker Travel Logo" 
              className="h-16 w-16 rounded-full"
            />
          </div>
          <h2 className="mt-6 text-center text-3xl font-extrabold text-white">
            تسجيل الدخول إلى حسابك
          </h2>
        </div>

        {error && (
          <div className="bg-red-500 text-white p-3 rounded-md">
            {error}
          </div>
        )}

        {otpSent ? (
          <div className="bg-green-500 text-white p-3 rounded-md">
            تم إرسال رابط تسجيل الدخول إلى بريدك الإلكتروني. يرجى التحقق من بريدك.
          </div>
        ) : (
          <form className="mt-8 space-y-6" onSubmit={method === 'password' ? handlePasswordLogin : handleOtpRequest}>
            <div>
              <label htmlFor="email" className="block text-sm font-medium text-gray-300">
                البريد الإلكتروني
              </label>
              <input
                id="email"
                name="email"
                type="email"
                autoComplete="email"
                required
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-700 placeholder-gray-500 text-white rounded-md focus:outline-none focus:ring-gold focus:border-gold focus:z-10 sm:text-sm bg-black-light"
                placeholder="ادخل بريدك الإلكتروني"
              />
            </div>

            {method === 'password' && (
              <div>
                <label htmlFor="password" className="block text-sm font-medium text-gray-300">
                  كلمة المرور
                </label>
                <input
                  id="password"
                  name="password"
                  type="password"
                  autoComplete="current-password"
                  required
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-700 placeholder-gray-500 text-white rounded-md focus:outline-none focus:ring-gold focus:border-gold focus:z-10 sm:text-sm bg-black-light"
                  placeholder="ادخل كلمة المرور"
                />
              </div>
            )}

            <div className="flex items-center justify-between">
              <div className="flex items-center">
                <button
                  type="button"
                  className={`mr-2 px-3 py-1 rounded-md text-sm ${method === 'password' ? 'bg-gold text-black' : 'bg-gray-700 text-white'}`}
                  onClick={() => setMethod('password')}
                >
                  كلمة المرور
                </button>
                <button
                  type="button"
                  className={`px-3 py-1 rounded-md text-sm ${method === 'otp' ? 'bg-gold text-black' : 'bg-gray-700 text-white'}`}
                  onClick={() => setMethod('otp')}
                >
                  رابط سحري
                </button>
              </div>

              {method === 'password' && (
                <div className="text-sm">
                  <Link href="/forgot-password" className="font-medium text-gold hover:text-gold-light">
                    نسيت كلمة المرور؟
                  </Link>
                </div>
              )}
            </div>

            <div>
              <button
                type="submit"
                disabled={isLoading}
                className="group relative w-full flex justify-center py-2 px-4 border border-transparent text-sm font-medium rounded-md text-black bg-gold hover:bg-gold-dark focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-gold disabled:opacity-50"
              >
                {isLoading ? 'جاري المعالجة...' : (method === 'password' ? 'تسجيل الدخول' : 'إرسال الرابط')}
              </button>
            </div>

            <div className="text-center">
              <span className="text-gray-400">ليس لديك حساب؟ </span>
              <Link href="/register" className="font-medium text-gold hover:text-gold-light">
                إنشاء حساب جديد
              </Link>
            </div>
          </form>
        )}
      </div>
    </div>
  )
}
import { useState, useEffect } from 'react'
import Head from 'next/head'
import { useAuth } from '../utils/AuthContext'
import { useRouter } from 'next/router'
import { supabase } from '../utils/supabaseClient'

export default function Profile() {
  const { user, logout } = useAuth()
  const router = useRouter()
  const [isLoading, setIsLoading] = useState(false)
  const [totpEnabled, setTotpEnabled] = useState(false)
  const [totpSecret, setTotpSecret] = useState('')
  const [totpQRCode, setTotpQRCode] = useState('')
  const [verificationCode, setVerificationCode] = useState('')
  const [message, setMessage] = useState('')

  useEffect(() => {
    if (!user) {
      router.push('/login')
      return
    }
    checkTOTPStatus()
  }, [user])

  const checkTOTPStatus = async () => {
    try {
      // التحقق من حالة TOTP للمستخدم
      const { data, error } = await supabase
        .from('user_security')
        .select('totp_enabled, totp_secret')
        .eq('user_id', user.id)
        .single()

      if (!error && data) {
        setTotpEnabled(data.totp_enabled)
        if (data.totp_enabled) {
          setTotpSecret('') // إخفاء السر عند التمكين
        }
      }
    } catch (error) {
      console.error('Error checking TOTP status:', error)
    }
  }

  const generateTOTP = async () => {
    setIsLoading(true)
    try {
      const response = await fetch('/api/auth/totp/generate', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ userId: user.id }),
      })

      const data = await response.json()

      if (response.ok) {
        setTotpSecret(data.secret)
        setTotpQRCode(data.qrCode)
        setMessage('تم إنشاء مفتاح TOTP. يرجى مسح الرمز باستخدام تطبيق المصادقة.')
      } else {
        setMessage(data.error || 'حدث خطأ أثناء إنشاء مفتاح TOTP')
      }
    } catch (error) {
      setMessage('حدث خطأ أثناء إنشاء مفتاح TOTP')
    } finally {
      setIsLoading(false)
    }
  }

  const verifyTOTP = async () => {
    if (!verificationCode) {
      setMessage('يرجى إدخال رمز التحقق')
      return
    }

    setIsLoading(true)
    try {
      const response = await fetch('/api/auth/totp/verify', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ 
          userId: user.id, 
          token: verificationCode,
          secret: totpSecret 
        }),
      })

      const data = await response.json()

      if (response.ok) {
        setMessage('تم تفعيل المصادقة الثنائية بنجاح!')
        setTotpEnabled(true)
        setTotpSecret('') // إخفاء السر بعد التفعيل
        setTotpQRCode('')
        setVerificationCode('')
      } else {
        setMessage(data.error || 'رمز التحقق غير صحيح')
      }
    } catch (error) {
      setMessage('حدث خطأ أثناء التحقق من الرمز')
    } finally {
      setIsLoading(false)
    }
  }

  const disableTOTP = async () => {
    setIsLoading(true)
    try {
      const response = await fetch('/api/auth/totp/disable', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ userId: user.id }),
      })

      const data = await response.json()

      if (response.ok) {
        setMessage('تم تعطيل المصادقة الثنائية')
        setTotpEnabled(false)
      } else {
        setMessage(data.error || 'حدث خطأ أثناء تعطيل المصادقة الثنائية')
      }
    } catch (error) {
      setMessage('حدث خطأ أثناء تعطيل المصادقة الثنائية')
    } finally {
      setIsLoading(false)
    }
  }

  if (!user) return null

  return (
    <div className="min-h-screen bg-black-light pt-20">
      <Head>
        <title>الملف الشخصي - Parker Travel</title>
      </Head>

      <div className="container mx-auto px-4 py-8">
        <div className="max-w-2xl mx-auto bg-black p-8 rounded-lg shadow-lg">
          <h1 className="text-3xl font-bold text-gold mb-6">الملف الشخصي</h1>

          <div className="mb-6">
            <h2 className="text-xl font-semibold text-white mb-2">معلومات المستخدم</h2>
            <p className="text-gray-300"><span className="font-medium">البريد الإلكتروني:</span> {user.email}</p>
            <p className="text-gray-300"><span className="font-medium">معرف المستخدم:</span> {user.id}</p>
          </div>

          <div className="mb-6">
            <h2 className="text-xl font-semibold text-white mb-4">المصادقة الثنائية (2FA)</h2>
            
            {message && (
              <div className={`p-3 rounded-md mb-4 ${message.includes('خطأ') ? 'bg-red-500' : 'bg-green-500'} text-white`}>
                {message}
              </div>
            )}

            {totpEnabled ? (
              <div>
                <p className="text-green-400 mb-4">المصادقة الثنائية مفعلة على حسابك.</p>
                <button
                  onClick={disableTOTP}
                  disabled={isLoading}
                  className="bg-red-600 text-white px-4 py-2 rounded-md hover:bg-red-700 disabled:opacity-50"
                >
                  {isLoading ? 'جاري المعالجة...' : 'تعطيل المصادقة الثنائية'}
                </button>
              </div>
            ) : (
              <div>
                {!totpSecret ? (
                  <button
                    onClick={generateTOTP}
                    disabled={isLoading}
                    className="bg-gold text-black px-4 py-2 rounded-md hover:bg-gold-dark disabled:opacity-50"
                  >
                    {isLoading ? 'جاري المعالجة...' : 'تفعيل المصادقة الثنائية'}
                  </button>
                ) : (
                  <div>
                    <p className="text-gray-300 mb-4">
                      يرجى مسح الرمز أدناه باستخدام تطبيق المصادقة مثل Google Authenticator أو Authy
                    </p>
                    
                    {totpQRCode && (
                      <div className="mb-4">
                        <img src={totpQRCode} alt="QR Code for TOTP" className="mx-auto" />
                      </div>
                    )}
                    
                    <p className="text-gray-300 mb-2">
                      أو أدخل المفتاح يدوياً: <code className="bg-gray-800 p-1 rounded">{totpSecret}</code>
                    </p>
                    
                    <div className="mb-4">
                      <label htmlFor="verificationCode" className="block text-gray-300 mb-2">
                        رمز التحقق من تطبيق المصادقة
                      </label>
                      <input
                        type="text"
                        id="verificationCode"
                        value={verificationCode}
                        onChange={(e) => setVerificationCode(e.target.value)}
                        className="w-full px-3 py-2 border border-gray-700 rounded-md bg-black-light text-white"
                        placeholder="أدخل الرمز المكون من 6 أرقام"
                      />
                    </div>
                    
                    <button
                      onClick={verifyTOTP}
                      disabled={isLoading || !verificationCode}
                      className="bg-gold text-black px-4 py-2 rounded-md hover:bg-gold-dark disabled:opacity-50"
                    >
                      {isLoading ? 'جاري التحقق...' : 'تفعيل المصادقة الثنائية'}
                    </button>
                  </div>
                )}
              </div>
            )}
          </div>

          <div className="mt-8">
            <button
              onClick={() => logout().then(() => router.push('/'))}
              className="bg-red-600 text-white px-4 py-2 rounded-md hover:bg-red-700"
            >
              تسجيل الخروج
            </button>
          </div>
        </div>
      </div>
    </div>
  )
}
import { supabase } from '../../../../utils/supabaseClient'
import speakeasy from 'speakeasy'
import QRCode from 'qrcode'

export default async function handler(req, res) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' })
  }

  try {
    const { userId } = req.body

    if (!userId) {
      return res.status(400).json({ error: 'User ID is required' })
    }

    // إنشاء سر TOTP جديد
    const secret = speakeasy.generateSecret({
      name: `Parker Travel (${userId})`,
      issuer: 'Parker Travel'
    })

    // إنشاء QR Code
    const qrCode = await QRCode.toDataURL(secret.otpauth_url)

    // حفظ السر في قاعدة البيانات (مع التشفير في بيئة الإنتاج)
    const { error } = await supabase
      .from('user_security')
      .upsert({
        user_id: userId,
        totp_secret: secret.base32, // في الإنتاج، يجب تشفير هذا الحقل
        totp_enabled: false,
        updated_at: new Date().toISOString()
      })

    if (error) {
      console.error('Error saving TOTP secret:', error)
      return res.status(500).json({ error: 'Failed to save TOTP secret' })
    }

    res.status(200).json({
      secret: secret.base32,
      qrCode: qrCode
    })
  } catch (error) {
    console.error('Error generating TOTP:', error)
    res.status(500).json({ error: 'Internal server error' })
  }
}
import { useState, useRef, useEffect } from 'react'

export default function AIChat() {
  const [messages, setMessages] = useState([])
  const [input, setInput] = useState('')
  const [isLoading, setIsLoading] = useState(false)
  const messagesEndRef = useRef(null)

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: "smooth" })
  }

  useEffect(() => {
    scrollToBottom()
  }, [messages])

  const handleSend = async () => {
    if (!input.trim()) return

    const userMessage = { role: 'user', content: input }
    setMessages(prev => [...prev, userMessage])
    setInput('')
    setIsLoading(true)

    try {
      const response = await fetch('/api/ai/chat', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ message: input }),
      })

      const data = await response.json()

      if (response.ok) {
        setMessages(prev => [...prev, { role: 'assistant', content: data.response }])
      } else {
        setMessages(prev => [...prev, { 
          role: 'assistant', 
          content: 'عذراً، حدث خطأ في المعالجة. يرجى المحاولة مرة أخرى.' 
        }])
      }
    } catch (error) {
      console.error('Error calling AI API:', error)
      setMessages(prev => [...prev, { 
        role: 'assistant', 
        content: 'عذراً، لا يمكن الاتصال بخدمة المساعدة حالياً. يرجى المحاولة لاحقاً.' 
      }])
    } finally {
      setIsLoading(false)
    }
  }

  return (
    <div className="flex flex-col h-96 bg-black-light rounded-lg shadow-lg border border-gold">
      <div className="p-4 border-b border-gold">
        <h3 className="text-lg font-semibold text-gold">مساعد Parker Travel</h3>
        <p className="text-sm text-gray-400">كيف يمكنني مساعدتك في رحلتك؟</p>
      </div>

      <div className="flex-1 overflow-y-auto p-4 space-y-4">
        {messages.length === 0 ? (
          <div className="text-center text-gray-500 mt-16">
            <i className="fas fa-robot text-4xl mb-4 text-gold"></i>
            <p>مرحباً! أنا مساعد Parker Travel. كيف يمكنني مساعدتك اليوم؟</p>
          </div>
        ) : (
          messages.map((msg, index) => (
            <div
              key={index}
              className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}
            >
              <div
                className={`max-w-xs md:max-w-md px-4 py-2 rounded-lg ${
                  msg.role === 'user'
                    ? 'bg-gold text-black'
                    : 'bg-gray-700 text-white'
                }`}
              >
                {msg.content}
              </div>
            </div>
          ))
        )}
        {isLoading && (
          <div className="flex justify-start">
            <div className="bg-gray-700 text-white px-4 py-2 rounded-lg">
              <i className="fas fa-circle-notch fa-spin mr-2"></i>
              جاري المعالجة...
            </div>
          </div>
        )}
        <div ref={messagesEndRef} />
      </div>

      <div className="p-4 border-t border-gold">
        <div className="flex">
          <input
            type="text"
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && handleSend()}
            disabled={isLoading}
            placeholder="اكتب رسالتك هنا..."
            className="flex-1 px-4 py-2 bg-black border border-gray-700 rounded-l-md text-white focus:outline-none focus:ring-2 focus:ring-gold"
          />
          <button
            onClick={handleSend}
            disabled={isLoading || !input.trim()}
            className="bg-gold text-black px-4 py-2 rounded-r-md hover:bg-gold-dark disabled:opacity-50"
          >
            <i className="fas fa-paper-plane"></i>
          </button>
        </div>
      </div>
    </div>
  )
}
export default async function handler(req, res) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' })
  }

  const { message } = req.body

  if (!message) {
    return res.status(400).json({ error: 'Message is required' })
  }

  try {
    const aiProvider = process.env.AI_PROVIDER || 'local'

    let response
    switch (aiProvider) {
      case 'openai':
        response = await callOpenAI(message)
        break
      case 'hf':
        response = await callHuggingFace(message)
        break
      case 'local':
      default:
        response = await callLocalAI(message)
        break
    }

    res.status(200).json({ response })
  } catch (error) {
    console.error('Error processing AI request:', error)
    res.status(500).json({ error: 'Failed to process request' })
  }
}

// دعم OpenAI
async function callOpenAI(message) {
  // في الإنتاج، استخدم API key من متغيرات البيئة
  const apiKey = process.env.OPENAI_API_KEY
  if (!apiKey) {
    return 'تهيئة خدمة الذكاء الاصطنغير غير مكتملة. يرجى الاتصال بالدعم.'
  }

  // محاكاة لاستدعاء OpenAI API (يحتاج تنفيذ حقيقي)
  return `هذا رد من نموذج OpenAI على: "${message}". في التنفيذ الكامل، سيتم استدعاء OpenAI API باستخدام المفتاح الموجود في متغيرات البيئة.`
}

// دعم Hugging Face
async function callHuggingFace(message) {
  // في الإنتاج، استخدم API key من متغيرات البيئة
  const apiKey = process.env.HF_API_KEY
  if (!apiKey) {
    return 'تهيئة خدمة Hugging Face غير مكتملة. يرجى الاتصال بالدعم.'
  }

  // محاكاة لاستدعاء Hugging Face API (يحتاج تنفيذ حقيقي)
  return `هذا رد من نموذج Hugging Face على: "${message}". في التنفيذ الكامل، سيتم استدعاء Hugging Face API باستخدام المفتاح الموجود في متغيرات البيئة.`
}

// دعم النماذج المحلية
async function callLocalAI(message) {
  // محاكاة لاستدعاء نموذج محلي
  // في التنفيذ الحقيقي، يمكن استخدام مكتبات مثل llama.cpp أو gpt4all
  
  // ردود مسبقة للأسئلة الشائعة
  const responses = {
    'سفر': 'نقدم مجموعة واسعة من خدمات السفر بما في ذلك حجوزات الطيران، الفنادق، والجولات السياحية.',
    'فنادق': 'يمكننا مساعدتك في حجز الفنادق في جميع أنحاء العالم بأسعار مميزة.',
    'تأشيرة': 'نساعدك في استخراج التأشيرات للعديد من الدول. يرجى تقديم تفاصيل أكثر عن الوجهة المطلوبة.',
    'سعر': 'أسعارنا تنافسية ونضمن لك أفضل العروض. أخبرنا بالخدمة التي تحتاجها وسنقدم لك أفضل سعر.',
    'شكر': 'شكراً لك على تواصلك مع Parker Travel. نحن هنا لمساعدتك دائماً.'
  }

  // البحث عن كلمات مفتاحية في الرسالة
  const lowerMessage = message.toLowerCase()
  let foundResponse = null

  for (const [keyword, response] of Object.entries(responses)) {
    if (lowerMessage.includes(keyword)) {
      foundResponse = response
      break
    }
  }

  if (foundResponse) {
    return foundResponse
  }

  // رد افتراضي
  return `شكراً لاستفسارك حول: "${message}". للأسف، حالياً أعمل في وضع مح有限ود. لتلقي مساعدة أكثر تفصيلاً، يرجى الاتصال بفريق الدعم لدينا على الرقم 920000000 أو عبر البريد الإلكتروني support@parkertravel.com.`
}
version: '3.8'

services:
  app:
    build: 
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/parkertravel
      - JWT_SECRET=your-jwt-secret-for-development
    volumes:
      - .:/app
      - /app/node_modules
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=parkertravel
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  postgres_data:
  # Parker Travel - نظام حجوزات السفر والسياحة

مشروع ويب متكامل لشركة Parker Travel المتخصصة في خدمات السفر والسياحة.

## المميزات

- نظام حجوزات متكامل للطيران والفنادق
- نظام مصادقة آمن مع دعم OTP عبر البريد الإلكتروني
- مصادقة ثنائية باستخدام TOTP (Google Authenticator)
- مساعد ذكاء اصطناعي للرد على استفسارات العملاء
- واجهة مستخدمresponsive تدعم اللغة العربية
- إمكانية النشر على منصات مجانية

## التقنيات المستخدمة

- **Frontend**: Next.js مع React
- **Styling**: Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth مع JWT
- **Deployment**: Vercel (Frontend), Supabase (Backend & Database)

## التهيئة والتشغيل المحلي

### المتطلبات المسبقة

- Node.js 18 أو أعلى
- npm أو yarn
- حساب Supabase مجاني

### خطوات التشغيل

1. استنسخ المستودع:
```bash
git clone <repository-url>
cd parker-travel
npm install
cp .env.example .env.local
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
JWT_SECRET=your-jwt-secret
npm run dev
