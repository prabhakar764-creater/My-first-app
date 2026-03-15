# My-first-app
It is a different app

import React, { useState } from 'react';
import Sidebar from './components/Sidebar';
import Dashboard from './components/Dashboard';
import RexaChat from './components/RexaChat';
import { AppSection } from './types';
import { Search, Bell, User as UserIcon, Menu } from 'lucide-react';

const App: React.FC = () => {
  const [activeSection, setActiveSection] = useState<AppSection>(AppSection.DASHBOARD);
  const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false);

  const renderContent = () => {
    switch (activeSection) {
      case AppSection.DASHBOARD:
        return <Dashboard />;
      case AppSection.CHAT:
        return <RexaChat />;
      case AppSection.WORKOUTS:
        return (
          <div className="flex flex-col items-center justify-center h-[60vh] text-center space-y-4">
            <div className="bg-emerald-50 p-6 rounded-full text-emerald-600">
              <Search size={48} />
            </div>
            <h2 className="text-2xl font-bold text-gray-800">Workouts Module</h2>
            <p className="text-gray-500 max-w-md">The personalized workout generator is coming soon! For now, you can ask Rexa for a specific routine in the chat.</p>
            <button 
              onClick={() => setActiveSection(AppSection.CHAT)}
              className="px-6 py-3 bg-emerald-600 text-white rounded-2xl font-semibold shadow-lg shadow-emerald-200"
            >
              Ask Rexa for a routine
            </button>
          </div>
        );
      case AppSection.NUTRITION:
        return (
          <div className="flex flex-col items-center justify-center h-[60vh] text-center space-y-4">
            <div className="bg-orange-50 p-6 rounded-full text-orange-600">
              <Search size={48} />
            </div>
            <h2 className="text-2xl font-bold text-gray-800">Nutrition Module</h2>
            <p className="text-gray-500 max-w-md">Our meal tracking system is being fine-tuned. Ask Rexa for healthy recipes or nutritional facts in the meantime.</p>
            <button 
              onClick={() => setActiveSection(AppSection.CHAT)}
              className="px-6 py-3 bg-emerald-600 text-white rounded-2xl font-semibold shadow-lg shadow-emerald-200"
            >
              Get recipes from Rexa
            </button>
          </div>
        );
      default:
        return <Dashboard />;
    }
  };

  return (
    <div className="flex min-h-screen bg-slate-50">
      <Sidebar activeSection={activeSection} setActiveSection={setActiveSection} />

      {/* Mobile Top Nav */}
      <div className="md:hidden fixed top-0 left-0 right-0 bg-white border-b border-gray-100 z-50 px-4 py-3 flex items-center justify-between">
        <div className="flex items-center gap-2">
          <div className="bg-emerald-500 p-1.5 rounded-lg">
            <Search className="text-white" size={18} />
          </div>
          <span className="font-bold text-lg">Rexa</span>
        </div>
        <button onClick={() => setIsMobileMenuOpen(!isMobileMenuOpen)} className="p-2 text-gray-500">
          <Menu size={24} />
        </button>
      </div>

      {/* Mobile Menu Overlay */}
      {isMobileMenuOpen && (
        <div className="md:hidden fixed inset-0 z-40 bg-white p-8 space-y-6 pt-20">
          {[
            { id: AppSection.DASHBOARD, label: 'Dashboard' },
            { id: AppSection.CHAT, label: 'Ask Rexa' },
            { id: AppSection.WORKOUTS, label: 'Workouts' },
            { id: AppSection.NUTRITION, label: 'Nutrition' },
          ].map(item => (
            <button 
              key={item.id}
              onClick={() => {
                setActiveSection(item.id);
                setIsMobileMenuOpen(false);
              }}
              className={`block w-full text-left text-2xl font-bold ${activeSection === item.id ? 'text-emerald-600' : 'text-gray-400'}`}
            >
              {item.label}
            </button>
          ))}
          <button onClick={() => setIsMobileMenuOpen(false)} className="absolute top-4 right-4 text-gray-400">
            Close
          </button>
        </div>
      )}

      <main className="flex-1 p-4 md:p-8 pt-20 md:pt-8 max-w-7xl mx-auto w-full">
        {/* Top bar for desktop */}
        <div className="hidden md:flex items-center justify-between mb-8">
          <div className="relative w-96">
            <Search className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400" size={18} />
            <input 
              type="text" 
              placeholder="Search your history or metrics..." 
              className="w-full pl-12 pr-4 py-3 bg-white border border-gray-100 rounded-2xl shadow-sm focus:outline-none focus:ring-2 focus:ring-emerald-500/10 focus:border-emerald-200 transition-all"
            />
          </div>
          <div className="flex items-center gap-4">
            <button className="p-3 bg-white border border-gray-100 rounded-2xl text-gray-500 hover:text-emerald-600 hover:bg-emerald-50 transition-all relative">
              <Bell size={20} />
              <span className="absolute top-3 right-3 w-2 h-2 bg-rose-500 rounded-full border-2 border-white"></span>
            </button>
            <div className="flex items-center gap-3 pl-4 border-l border-gray-200">
              <div className="text-right">
                <p className="text-sm font-bold text-gray-900 leading-tight">Alex Thompson</p>
                <p className="text-[10px] text-gray-400 font-medium uppercase tracking-tighter">Premium Member</p>
              </div>
              <div className="w-12 h-12 bg-emerald-100 rounded-2xl flex items-center justify-center text-emerald-700 shadow-inner">
                <UserIcon size={24} />
              </div>
            </div>
          </div>
        </div>

        {renderContent()}
      </main>
    </div>
  );
};

export default App;
