import React, { useState, useEffect } from 'react';
import { createRoot } from 'react-dom/client';
import { AnimatePresence, motion } from 'framer-motion';
import { Clipboard, Smartphone, FolderSync, Settings, QrCode, ArrowDownToLine, ArrowUpFromLine, X, Copy, CheckCircle2, AlertTriangle, Bluetooth, BatteryCharging, Battery, BatteryMedium, BatteryLow, BatteryFull, FileText, Image, FileArchive, MessageSquare, Sun, Moon, LogOut, Home, ArrowLeft, Square } from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from 'firebase/auth';
import { getFirestore, doc, setDoc, onSnapshot, collection, query, orderBy, addDoc, serverTimestamp, getDocs } from 'firebase/firestore';

const App = () => {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [modalTitle, setModalTitle] = useState('');
  const [modalContent, setModalContent] = useState(null);
  const [connectionStatus, setConnectionStatus] = useState('disconnected');
  const [ipAddress, setIpAddress] = useState('');
  const [password, setPassword] = useState('');
  const [connectionMethod, setConnectionMethod] = useState('ip');
  const [isScanning, setIsScanning] = useState(false);
  const [phoneBattery, setPhoneBattery] = useState(75);
  const [phoneNotifications, setPhoneNotifications] = useState([]);
  const [pasteShortcut, setPasteShortcut] = useState('Ctrl + Shift + V');
  const [clipboardContent, setClipboardContent] = useState('');
  const [receivedFiles, setReceivedFiles] = useState([]);
  const [db, setDb] = useState(null);
  const [auth, setAuth] = useState(null);
  const [userId, setUserId] = useState(null);
  const [theme, setTheme] = useState('dark');
  const [isLoading, setIsLoading] = useState(true);

  // Initialize Firebase and set up authentication
  useEffect(() => {
    const initializeFirebase = async () => {
      try {
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
        const app = initializeApp(firebaseConfig);
        const dbInstance = getFirestore(app);
        const authInstance = getAuth(app);
        setDb(dbInstance);
        setAuth(authInstance);

        onAuthStateChanged(authInstance, (user) => {
          if (user) {
            setUserId(user.uid);
            console.log('Firebase user authenticated:', user.uid);
          } else {
            console.log('No user signed in. Signing in anonymously...');
            const signIn = async () => {
              try {
                const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
                if (initialAuthToken) {
                  await signInWithCustomToken(authInstance, initialAuthToken);
                } else {
                  await signInAnonymously(authInstance);
                }
              } catch (error) {
                console.error('Error during sign-in:', error);
              }
            };
            signIn();
          }
          setIsLoading(false);
        });
      } catch (error) {
        console.error('Failed to initialize Firebase:', error);
        setIsLoading(false);
      }
    };
    initializeFirebase();
  }, []);

  // Sync state with Firestore
  useEffect(() => {
    if (db && userId) {
      const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
      const userDocRef = doc(db, 'artifacts', appId, 'users', userId);

      // Listen for settings changes
      const settingsUnsub = onSnapshot(userDocRef, (docSnap) => {
        if (docSnap.exists()) {
          const data = docSnap.data();
          if (data.pasteShortcut) setPasteShortcut(data.pasteShortcut);
          if (data.theme) setTheme(data.theme);
        } else {
          console.log("No settings found for user, creating default settings.");
          setDoc(userDocRef, { pasteShortcut, theme, createdAt: serverTimestamp() }, { merge: true });
        }
      }, (error) => console.error("Error fetching settings:", error));

      // Listen for received files
      const filesCollectionRef = collection(db, 'artifacts', appId, 'users', userId, 'receivedFiles');
      const filesUnsub = onSnapshot(filesCollectionRef, (querySnapshot) => {
        const files = [];
        querySnapshot.forEach((doc) => files.push({ id: doc.id, ...doc.data() }));
        // Sort files by timestamp to ensure consistent order
        files.sort((a, b) => (a.createdAt?.seconds || 0) - (b.createdAt?.seconds || 0));
        setReceivedFiles(files);
        console.log("Received files updated from Firestore.");
      }, (error) => console.error("Error fetching files:", error));

      return () => {
        settingsUnsub();
        filesUnsub();
      };
    }
  }, [db, userId, pasteShortcut, theme]);

  // Handle saving the shortcut to Firestore
  const handleSaveShortcutToDb = (shortcut) => {
    if (db && userId) {
      const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
      const userDocRef = doc(db, 'artifacts', appId, 'users', userId);
      setDoc(userDocRef, { pasteShortcut: shortcut }, { merge: true })
        .then(() => console.log('Shortcut saved successfully!'))
        .catch(error => console.error('Error saving shortcut:', error));
    }
  };

  // Handle saving the theme to Firestore
  const handleSaveThemeToDb = (newTheme) => {
    if (db && userId) {
      const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
      const userDocRef = doc(db, 'artifacts', appId, 'users', userId);
      setDoc(userDocRef, { theme: newTheme }, { merge: true })
        .then(() => console.log('Theme saved successfully!'))
        .catch(error => console.error('Error saving theme:', error));
    }
  };
  
  const handleOpenModal = (title, content) => {
    setModalTitle(title);
    setModalContent(content);
    setIsModalOpen(true);
  };

  const handleCloseModal = () => {
    setIsModalOpen(false);
    setConnectionStatus('disconnected');
    setConnectionMethod('ip');
    setIpAddress('');
    setPassword('');
    setIsScanning(false);
  };

  const handleCopyToClipboard = (text) => {
    navigator.clipboard.writeText(text)
      .then(() => console.log("Copied to PC clipboard successfully!"))
      .catch((err) => console.error("Failed to copy text: ", err));
  };
  
  useEffect(() => {
    const fetchClipboard = async () => {
      try {
        const text = await navigator.clipboard.readText();
        setClipboardContent(text);
      } catch (err) {
        console.error("Failed to read clipboard content: ", err);
      }
    };
    const interval = setInterval(fetchClipboard, 2000);
    return () => clearInterval(interval);
  }, []);

  useEffect(() => {
    const batteryInterval = setInterval(() => setPhoneBattery(prev => Math.max(0, prev - 1)), 10000);
    const notificationInterval = setInterval(() => {
      const newNotification = {
        id: Date.now(),
        text: `You have a new message! (${Math.floor(Math.random() * 100)})`,
        app: 'Messages'
      };
      setPhoneNotifications(prev => [...prev, newNotification]);
    }, 15000);
    return () => {
      clearInterval(batteryInterval);
      clearInterval(notificationInterval);
    };
  }, []);

  const getBatteryIcon = (percentage) => {
    if (percentage > 75) return <BatteryFull size={20} />;
    if (percentage > 50) return <BatteryMedium size={20} />;
    if (percentage > 20) return <BatteryLow size={20} />;
    return <Battery size={20} className="text-red-500" />;
  };

  const handleConnectIP = () => {
    setConnectionStatus('connecting');
    setTimeout(() => {
      if (ipAddress === '192.168.1.100' && password === 'testpassword') {
        setConnectionStatus('connected');
      } else {
        setConnectionStatus('error');
      }
    }, 2000);
  };

  const handleConnectBluetooth = () => {
    setIsScanning(true);
    setConnectionStatus('connecting');
    setTimeout(() => {
      setConnectionStatus('connected');
      setIsScanning(false);
    }, 3000);
  };

  const handleAddReceivedFile = (file) => {
    if (db && userId) {
      const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
      const filesCollectionRef = collection(db, 'artifacts', appId, 'users', userId, 'receivedFiles');
      addDoc(filesCollectionRef, { ...file, createdAt: serverTimestamp() })
        .then(() => console.log('File added to Firestore!'))
        .catch(error => console.error('Error adding file:', error));
    }
  };

  const toggleTheme = () => {
    const newTheme = theme === 'dark' ? 'light' : 'dark';
    setTheme(newTheme);
    handleSaveThemeToDb(newTheme);
  };

  useEffect(() => {
    document.documentElement.className = theme;
  }, [theme]);

  if (isLoading) {
    return <div className="min-h-screen flex items-center justify-center bg-gray-950 text-white">Loading app...</div>;
  }
  
  return (
    <div className={`min-h-screen font-sans flex flex-col ${theme === 'dark' ? 'bg-gray-950 text-gray-100' : 'bg-gray-100 text-gray-950'}`}>
      {/* Header */}
      <header className={`flex justify-between items-center p-6 ${theme === 'dark' ? 'border-b border-gray-800' : 'border-b border-gray-200'}`}>
        <div className="flex items-center space-x-3">
          <Smartphone className="text-indigo-500" size={32} />
          <h1 className="text-3xl font-extrabold">Ecosystem Hub</h1>
        </div>
        <div className="flex items-center space-x-4">
          <button 
            onClick={() => handleOpenModal('Messaging', <MessagingModalContent db={db} userId={userId} theme={theme} />)} 
            className={`p-2 rounded-full transition-colors ${theme === 'dark' ? 'text-gray-400 hover:text-indigo-400' : 'text-gray-600 hover:text-indigo-600'}`}
          >
            <MessageSquare size={24} />
          </button>
          <button 
            onClick={() => handleOpenModal('Settings', <SettingsModalContent pasteShortcut={pasteShortcut} setPasteShortcut={setPasteShortcut} onClose={handleCloseModal} handleSaveShortcutToDb={handleSaveShortcutToDb} theme={theme} toggleTheme={toggleTheme} />)} 
            className={`p-2 rounded-full transition-colors ${theme === 'dark' ? 'text-gray-400 hover:text-indigo-400' : 'text-gray-600 hover:text-indigo-600'}`}
          >
            <Settings size={24} />
          </button>
        </div>
      </header>

      {/* Main Content */}
      <main className="flex-1 overflow-auto">
        <div className="py-6">
          <h2 className="text-4xl font-bold text-center mb-8">Your Connected Devices</h2>
          <Dashboard />
        </div>
      </main>

      {/* Modal for features */}
      <Modal title={modalTitle} isOpen={isModalOpen} onClose={handleCloseModal} theme={theme}>
        {modalContent}
      </Modal>

    </div>
  );

  function Dashboard() {
    return (
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 p-6">
        <Card
          icon={Clipboard}
          title="Universal Clipboard"
          description="Seamlessly copy and paste between your phone and PC."
          onClick={() => handleOpenModal('Universal Clipboard', <ClipboardModalContent clipboardContent={clipboardContent} pasteShortcut={pasteShortcut} theme={theme} />)}
          buttonText="View Clipboard"
        />
        <Card
          icon={Smartphone}
          title="Screen Mirroring"
          description="Control your phone from your PC with a live screen view."
          onClick={() => handleOpenModal('Screen Mirroring', <ScreenMirroringModalContent 
            handleConnectIP={handleConnectIP} 
            handleConnectBluetooth={handleConnectBluetooth}
            connectionStatus={connectionStatus} 
            ipAddress={ipAddress} 
            setIpAddress={setIpAddress} 
            password={password} 
            setPassword={setPassword} 
            connectionMethod={connectionMethod} 
            setConnectionMethod={setConnectionMethod} 
            isScanning={isScanning}
            phoneBattery={phoneBattery}
            phoneNotifications={phoneNotifications}
            theme={theme}
          />)}
          buttonText="Mirror Device"
        />
        <Card
          icon={FolderSync}
          title="Data Transfer"
          description="Effortlessly send files and folders between your devices."
          onClick={() => handleOpenModal('Data Transfer', <DataTransferModalContent receivedFiles={receivedFiles} handleAddReceivedFile={handleAddReceivedFile} theme={theme} />)}
          buttonText="Transfer Files"
        />
      </div>
    );
  }

  function ClipboardModalContent({ clipboardContent, pasteShortcut, theme }) {
    const [pcText, setPcText] = useState('');
  
    useEffect(() => {
      const handleKeyDown = (e) => {
        const shortcutKeys = pasteShortcut.split(' + ').map(key => key.toLowerCase());
        const isCtrl = shortcutKeys.includes('ctrl') && e.ctrlKey;
        const isShift = shortcutKeys.includes('shift') && e.shiftKey;
        const isV = shortcutKeys.includes('v') && e.key.toLowerCase() === 'v';
        const isM = shortcutKeys.includes('m') && e.key.toLowerCase() === 'm';

        if (isCtrl && isV && isM) {
          e.preventDefault();
          setPcText(prevText => prevText + clipboardContent);
        }
      };
      window.addEventListener('keydown', handleKeyDown);
      return () => window.removeEventListener('keydown', handleKeyDown);
    }, [clipboardContent, pasteShortcut]);
  
    const handleCopyToPCClipboard = () => {
      navigator.clipboard.writeText(pcText)
        .then(() => console.log("Copied from PC text area to clipboard successfully!"))
        .catch((err) => console.error("Failed to copy text: ", err));
    };
  
    return (
      <div className="p-4">
        <h3 className={`text-lg font-semibold mb-2 ${theme === 'dark' ? 'text-white' : 'text-gray-900'}`}>Phone's Clipboard Content</h3>
        <div className={`rounded-lg p-4 text-sm font-mono break-all ${theme === 'dark' ? 'bg-gray-800 text-white' : 'bg-gray-200 text-gray-900'}`}>
          {clipboardContent || "Your phone clipboard is empty."}
        </div>
        <button
          onClick={() => handleCopyToClipboard(clipboardContent)}
          disabled={!clipboardContent}
          className="mt-4 w-full bg-indigo-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-indigo-600 transition-colors disabled:opacity-50"
        >
          Copy to PC Clipboard
        </button>
        <div className="mt-6">
          <h3 className={`text-lg font-semibold mb-2 ${theme === 'dark' ? 'text-white' : 'text-gray-900'}`}>PC Text Area</h3>
          <p className={`text-sm mb-2 ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>Use **{pasteShortcut}** to paste content from your phone's clipboard.</p>
          <textarea
            value={pcText}
            onChange={(e) => setPcText(e.target.value)}
            className={`w-full h-32 p-3 rounded-lg border focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm ${theme === 'dark' ? 'bg-gray-800 text-white border-gray-700' : 'bg-gray-200 text-gray-900 border-gray-300'}`}
            placeholder="Type or use your custom shortcut to paste content from your phone..."
          />
          <button
            onClick={handleCopyToPCClipboard}
            className={`mt-4 w-full font-bold py-2 px-4 rounded-lg transition-colors ${theme === 'dark' ? 'bg-gray-700 text-white hover:bg-gray-600' : 'bg-gray-300 text-gray-900 hover:bg-gray-400'}`}
          >
            Copy PC Text to Clipboard
          </button>
        </div>
      </div>
    );
  }

  function ScreenMirroringModalContent({ 
    handleConnectIP, 
    handleConnectBluetooth,
    connectionStatus, 
    ipAddress, 
    setIpAddress, 
    password, 
    setPassword,
    connectionMethod,
    setConnectionMethod,
    isScanning,
    phoneBattery,
    phoneNotifications,
    theme
  }) {
    const [clickCount, setClickCount] = useState(0);
    const [screenState, setScreenState] = useState('app'); // 'app', 'home', 'recents'
    return (
      <div className="p-4 flex flex-col items-center justify-center space-y-4">
        {connectionStatus === 'connected' ? (
          <>
            <div className={`w-64 h-96 rounded-2xl shadow-xl flex flex-col p-2 overflow-hidden ${theme === 'dark' ? 'bg-gray-900' : 'bg-gray-200'}`}>
              <div className={`flex justify-between items-center px-2 py-1 text-xs font-mono ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>
                <span>9:41 AM</span>
                <div className="flex items-center space-x-1">
                  <span>{phoneBattery}%</span>
                  {getBatteryIcon(phoneBattery)}
                </div>
              </div>
              <div className={`flex-1 overflow-y-auto p-4 space-y-4 scrollbar-thumb-indigo-500 scrollbar-track-transparent ${theme === 'dark' ? 'text-gray-100' : 'text-gray-900'}`}>
                {screenState === 'home' && (
                  <div className="flex flex-col items-center justify-center h-full">
                    <Home size={64} className="text-indigo-400" />
                    <p className="mt-4 text-xl font-bold">Home Screen</p>
                    <p className={`text-sm ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>You are on the main home screen.</p>
                  </div>
                )}
                {screenState === 'app' && (
                  <>
                    <h3 className="text-2xl font-bold">Welcome to your Mirrored Screen!</h3>
                    <p className="text-sm">This is a simulation of your phone's screen. The button below is interactive.</p>
                    <h4 className={`text-lg font-semibold pb-2 ${theme === 'dark' ? 'border-b border-gray-700' : 'border-b border-gray-300'}`}>Notifications</h4>
                    {phoneNotifications.length > 0 ? (
                      <div className="space-y-2">
                        {phoneNotifications.map(notification => (
                          <div key={notification.id} className={`p-3 rounded-lg ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-300'}`}>
                            <p className={`text-xs ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>{notification.app}</p>
                            <p className="font-semibold">{notification.text}</p>
                          </div>
                        ))}
                      </div>
                    ) : (
                      <p className={`text-sm ${theme === 'dark' ? 'text-gray-500' : 'text-gray-500'}`}>No new notifications.</p>
                    )}
                  </>
                )}
                 {screenState === 'recents' && (
                  <div className="flex flex-col items-center justify-center h-full">
                    <Square size={64} className="text-indigo-400" />
                    <p className="mt-4 text-xl font-bold">Recent Apps</p>
                    <p className={`text-sm ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>This is a list of your recent apps.</p>
                    <ul className="mt-4 w-full">
                      <li className={`p-2 rounded-lg ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-300'}`}>Messages</li>
                      <li className={`p-2 rounded-lg ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-300'}`}>Browser</li>
                      <li className={`p-2 rounded-lg ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-300'}`}>Settings</li>
                    </ul>
                  </div>
                )}
              </div>
              <div className={`p-2 border-t border-gray-700 flex justify-around`}>
                <button onClick={() => setScreenState('app')} className="p-2 text-gray-400 hover:text-indigo-400 transition-colors"><ArrowLeft size={24} /></button>
                <button onClick={() => setScreenState('home')} className="p-2 text-gray-400 hover:text-indigo-400 transition-colors"><Home size={24} /></button>
                <button onClick={() => setScreenState('recents')} className="p-2 text-gray-400 hover:text-indigo-400 transition-colors"><Square size={24} /></button>
              </div>
            </div>
            <div className="flex items-center space-x-2 text-green-500 font-bold">
              <CheckCircle2 size={20} />
              <span>Connected to Device</span>
            </div>
          </>
        ) : (
          <>
            <div className="flex justify-center space-x-4 mb-4 w-full">
              <button
                onClick={() => setConnectionMethod('bluetooth')}
                className={`flex-1 flex items-center justify-center space-x-2 py-2 px-4 rounded-lg font-bold transition-colors ${
                  connectionMethod === 'bluetooth' ? 'bg-indigo-600 text-white' : (theme === 'dark' ? 'bg-gray-700 text-gray-300 hover:bg-gray-600' : 'bg-gray-300 text-gray-900 hover:bg-gray-400')
                }`}
              >
                <Bluetooth size={20} />
                <span>Bluetooth</span>
              </button>
              <button
                onClick={() => setConnectionMethod('ip')}
                className={`flex-1 flex items-center justify-center space-x-2 py-2 px-4 rounded-lg font-bold transition-colors ${
                  connectionMethod === 'ip' ? 'bg-indigo-600 text-white' : (theme === 'dark' ? 'bg-gray-700 text-gray-300 hover:bg-gray-600' : 'bg-gray-300 text-gray-900 hover:bg-gray-400')
                }`}
              >
                <span>Manual IP</span>
              </button>
              <button
                onClick={() => setConnectionMethod('qr')}
                className={`flex-1 flex items-center justify-center space-x-2 py-2 px-4 rounded-lg font-bold transition-colors ${
                  connectionMethod === 'qr' ? 'bg-indigo-600 text-white' : (theme === 'dark' ? 'bg-gray-700 text-gray-300 hover:bg-gray-600' : 'bg-gray-300 text-gray-900 hover:bg-gray-400')
                }`}
              >
                <QrCode size={20} />
                <span>QR Code</span>
              </button>
            </div>

            {connectionMethod === 'ip' && (
              <>
                <div className="flex flex-col space-y-2 w-full">
                  <label className={`font-medium ${theme === 'dark' ? 'text-gray-300' : 'text-gray-600'}`}>IP Address</label>
                  <input 
                    type="text" 
                    value={ipAddress} 
                    onChange={(e) => setIpAddress(e.target.value)} 
                    className={`border rounded-lg p-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 ${theme === 'dark' ? 'bg-gray-800 text-white border-gray-700 placeholder-gray-500' : 'bg-gray-200 text-gray-900 border-gray-300 placeholder-gray-500'}`} 
                    placeholder="192.168.1.100" 
                  />
                </div>
                <div className="flex flex-col space-y-2 w-full">
                  <label className={`font-medium ${theme === 'dark' ? 'text-gray-300' : 'text-gray-600'}`}>Password</label>
                  <input 
                    type="password" 
                    value={password} 
                    onChange={(e) => setPassword(e.target.value)} 
                    className={`border rounded-lg p-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 ${theme === 'dark' ? 'bg-gray-800 text-white border-gray-700 placeholder-gray-500' : 'bg-gray-200 text-gray-900 border-gray-300 placeholder-gray-500'}`} 
                    placeholder="Enter password" 
                  />
                </div>
                <button 
                  onClick={handleConnectIP}
                  disabled={connectionStatus === 'connecting'}
                  className="w-full bg-indigo-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-indigo-600 transition-colors disabled:bg-indigo-400"
                >
                  {connectionStatus === 'connecting' ? 'Connecting...' : 'Connect to Device'}
                </button>
                {connectionStatus === 'error' && (
                  <div className="flex items-center space-x-2 text-red-500 font-bold">
                    <AlertTriangle size={20} />
                    <span>Connection failed. Please check IP and password.</span>
                  </div>
                )}
              </>
            )}

            {connectionMethod === 'bluetooth' && (
              <div className="w-full text-center">
                <p className={`text-sm mb-4 ${theme === 'dark' ? 'text-gray-300' : 'text-gray-600'}`}>Make sure your phone's Bluetooth is on and it's near your PC.</p>
                <button 
                  onClick={handleConnectBluetooth}
                  disabled={isScanning || connectionStatus === 'connecting'}
                  className="w-full bg-indigo-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-indigo-600 transition-colors disabled:bg-indigo-400"
                >
                  {isScanning ? 'Scanning for devices...' : 'Scan for Nearby Devices'}
                </button>
                {isScanning && (
                  <motion.div
                    initial={{ opacity: 0 }}
                    animate={{ opacity: 1 }}
                    transition={{ repeat: Infinity, duration: 1, ease: "easeInOut" }}
                    className="mt-4 flex items-center justify-center text-indigo-400"
                  >
                    <Bluetooth size={24} />
                  </motion.div>
                )}
              </div>
            )}
            
            {connectionMethod === 'qr' && (
              <div className="w-full text-center">
                <p className={`text-sm mb-4 ${theme === 'dark' ? 'text-gray-300' : 'text-gray-600'}`}>Scan this QR code with the companion app on your phone to connect instantly.</p>
                <div className={`w-48 h-48 mx-auto rounded-lg p-2 flex items-center justify-center ${theme === 'dark' ? 'bg-white' : 'bg-gray-900'}`}>
                  <div className={`w-full h-full flex items-center justify-center ${theme === 'dark' ? 'bg-gray-900' : 'bg-white'}`}>
                    <QrCode size={96} className={`${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`} />
                  </div>
                </div>
              </div>
            )}
          </>
        )}
      </div>
    );
  }

  function getFileIcon(fileName) {
    const extension = fileName.split('.').pop().toLowerCase();
    switch (extension) {
      case 'txt':
      case 'pdf':
      case 'doc':
      case 'docx':
        return <FileText size={20} className="text-gray-400" />;
      case 'jpg':
      case 'jpeg':
      case 'png':
      case 'gif':
        return <Image size={20} className="text-blue-400" />;
      case 'zip':
      case 'rar':
      case '7z':
        return <FileArchive size={20} className="text-yellow-400" />;
      default:
        return <FileText size={20} className="text-gray-400" />;
    }
  }

  function DataTransferModalContent({ receivedFiles, handleAddReceivedFile, theme }) {
    const [selectedFile, setSelectedFile] = useState(null);
    const [transferProgress, setTransferProgress] = useState(0);
    const [isTransferring, setIsTransferring] = useState(false);

    useEffect(() => {
      if (!isTransferring) {
        const incomingFileInterval = setInterval(() => {
          const newFile = { id: Date.now(), name: `File_from_phone_${Date.now()}.txt`, size: '1.2 MB' };
          handleAddReceivedFile(newFile);
        }, 20000);
        return () => clearInterval(incomingFileInterval);
      }
    }, [isTransferring, handleAddReceivedFile]);

    const handleFileChange = (e) => {
      setSelectedFile(e.target.files[0]);
    };

    const handleFileSend = () => {
      if (!selectedFile) return;
      setIsTransferring(true);
      setTransferProgress(0);
      const interval = setInterval(() => {
        setTransferProgress(prev => {
          if (prev >= 100) {
            clearInterval(interval);
            setIsTransferring(false);
            console.log("File sent successfully!");
            const newFile = { name: selectedFile.name, size: (selectedFile.size / 1024 / 1024).toFixed(2) + ' MB' };
            handleAddReceivedFile(newFile);
            setSelectedFile(null);
            return 100;
          }
          return prev + 5;
        });
      }, 100);
    };

    return (
      <div className="p-4 flex flex-col space-y-6">
        <div className={`flex flex-col space-y-3 p-4 rounded-lg ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-200'}`}>
          <label className={`font-medium text-lg ${theme === 'dark' ? 'text-gray-300' : 'text-gray-600'}`}>Send file to phone:</label>
          <div className="flex items-center space-x-2">
            <input 
              type="file" 
              onChange={handleFileChange}
              className={`flex-1 text-sm file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-indigo-500 file:text-white hover:file:bg-indigo-600 ${theme === 'dark' ? 'text-gray-300' : 'text-gray-900'}`}
            />
            <button 
              onClick={handleFileSend}
              disabled={!selectedFile || isTransferring}
              className="p-2 bg-indigo-500 text-white rounded-full hover:bg-indigo-600 transition-colors disabled:bg-indigo-400"
            >
              <ArrowUpFromLine size={20} />
            </button>
          </div>
          {isTransferring && (
            <div className={`mt-2 w-full rounded-full h-2.5 ${theme === 'dark' ? 'bg-gray-700' : 'bg-gray-300'}`}>
              <div 
                className="bg-indigo-500 h-2.5 rounded-full transition-all duration-300" 
                style={{ width: `${transferProgress}%` }}
              ></div>
            </div>
          )}
          {selectedFile && !isTransferring && transferProgress === 0 && (
            <p className={`text-sm mt-2 ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>Ready to send: **{selectedFile.name}**</p>
          )}
          {transferProgress === 100 && (
            <p className="text-sm text-green-400 mt-2">Transfer complete!</p>
          )}
        </div>
        <div className={`flex flex-col space-y-3 p-4 rounded-lg ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-200'}`}>
          <label className={`font-medium text-lg ${theme === 'dark' ? 'text-gray-300' : 'text-gray-600'}`}>Received files from phone:</label>
          <div className={`rounded-lg max-h-48 overflow-y-auto ${theme === 'dark' ? 'bg-gray-900' : 'bg-gray-300'}`}>
            {receivedFiles.length > 0 ? (
              <ul className={`divide-y ${theme === 'dark' ? 'divide-gray-700' : 'divide-gray-400'}`}>
                {receivedFiles.map(file => (
                  <li key={file.id} className={`flex items-center justify-between p-3 transition-colors ${theme === 'dark' ? 'hover:bg-gray-700' : 'hover:bg-gray-400'}`}>
                    <div className="flex items-center space-x-3">
                      {getFileIcon(file.name)}
                      <div>
                        <p className={`text-sm font-semibold ${theme === 'dark' ? 'text-white' : 'text-gray-900'}`}>{file.name}</p>
                        <p className={`text-xs ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>{file.size}</p>
                      </div>
                    </div>
                    <button className="text-indigo-400 hover:text-indigo-300 transition-colors">
                      <ArrowDownToLine size={20} />
                    </button>
                  </li>
                ))}
              </ul>
            ) : (
              <p className={`p-4 text-center text-sm ${theme === 'dark' ? 'text-gray-500' : 'text-gray-600'}`}>No files received yet.</p>
            )}
          </div>
        </div>
      </div>
    );
  }

  function MessagingModalContent({ db, userId, theme }) {
    const [messages, setMessages] = useState([]);
    const [newMessage, setNewMessage] = useState('');
    const messagesEndRef = React.useRef(null);
  
    useEffect(() => {
      if (db && userId) {
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const messagesCollectionRef = collection(db, 'artifacts', appId, 'users', userId, 'messages');
        const q = query(messagesCollectionRef, orderBy('createdAt'));
  
        const unsub = onSnapshot(q, (querySnapshot) => {
          const fetchedMessages = [];
          querySnapshot.forEach((doc) => {
            fetchedMessages.push({ id: doc.id, ...doc.data() });
          });
          setMessages(fetchedMessages);
        });
  
        return () => unsub();
      }
    }, [db, userId]);
  
    useEffect(() => {
      if (messagesEndRef.current) {
        messagesEndRef.current.scrollIntoView({ behavior: 'smooth' });
      }
    }, [messages]);
  
    const handleSendMessage = async (e) => {
      e.preventDefault();
      if (newMessage.trim() === '') return;
  
      if (db && userId) {
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const messagesCollectionRef = collection(db, 'artifacts', appId, 'users', userId, 'messages');
        await addDoc(messagesCollectionRef, {
          text: newMessage,
          createdAt: serverTimestamp(),
          sender: 'PC'
        });
        setNewMessage('');
      }
    };
  
    return (
      <div className="flex flex-col h-[60vh]">
        <div className={`flex-1 overflow-y-auto p-4 space-y-4 ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-200'}`}>
          {messages.map(msg => (
            <div key={msg.id} className={`flex ${msg.sender === 'PC' ? 'justify-end' : 'justify-start'}`}>
              <motion.div 
                initial={{ opacity: 0, scale: 0.9 }}
                animate={{ opacity: 1, scale: 1 }}
                className={`max-w-[70%] p-3 rounded-xl shadow-lg text-sm ${
                  msg.sender === 'PC' ? 'bg-indigo-500 text-white rounded-br-none' : (theme === 'dark' ? 'bg-gray-700 text-white rounded-bl-none' : 'bg-gray-300 text-gray-900 rounded-bl-none')
                }`}
              >
                {msg.text}
              </motion.div>
            </div>
          ))}
          <div ref={messagesEndRef} />
        </div>
        <form onSubmit={handleSendMessage} className={`p-4 flex space-x-2 ${theme === 'dark' ? 'border-t border-gray-700 bg-gray-900' : 'border-t border-gray-300 bg-white'}`}>
          <input
            type="text"
            value={newMessage}
            onChange={(e) => setNewMessage(e.target.value)}
            className={`flex-1 rounded-lg p-2 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-sm ${theme === 'dark' ? 'bg-gray-800 text-white' : 'bg-gray-100 text-gray-900'}`}
            placeholder="Type a message..."
          />
          <button 
            type="submit"
            className="bg-indigo-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-indigo-600 transition-colors"
          >
            Send
          </button>
        </form>
      </div>
    );
  }

  function SettingsModalContent({ pasteShortcut, setPasteShortcut, onClose, handleSaveShortcutToDb, theme, toggleTheme }) {
    const [isRecording, setIsRecording] = useState(false);
    const [newShortcut, setNewShortcut] = useState('');
  
    const handleStartRecording = () => {
      setIsRecording(true);
      setNewShortcut('');
    };
  
    useEffect(() => {
      if (isRecording) {
        const handleKeyDown = (e) => {
          e.preventDefault();
          const keys = [];
          if (e.ctrlKey) keys.push('Ctrl');
          if (e.shiftKey) keys.push('Shift');
          if (e.altKey) keys.push('Alt');
          if (!['Control', 'Shift', 'Alt'].includes(e.key)) {
            keys.push(e.key.toUpperCase());
          }
          setNewShortcut(keys.join(' + '));
        };
        window.addEventListener('keydown', handleKeyDown);
        return () => window.removeEventListener('keydown', handleKeyDown);
      }
    }, [isRecording]);
  
    const handleSaveShortcut = () => {
      if (newShortcut) {
        setPasteShortcut(newShortcut);
        handleSaveShortcutToDb(newShortcut);
      }
      setIsRecording(false);
      onClose();
    };
  
    return (
      <div className="p-4 space-y-6">
        {/* Keyboard Shortcuts */}
        <div className={`flex flex-col space-y-2 p-4 rounded-lg ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-200'}`}>
          <h3 className={`text-lg font-semibold ${theme === 'dark' ? 'text-white' : 'text-gray-900'}`}>Keyboard Shortcuts</h3>
          <p className={`text-sm ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>Customize the shortcut to paste from your phone's clipboard.</p>
          <div className="flex flex-col space-y-2 mt-4">
            <label className={`font-medium ${theme === 'dark' ? 'text-gray-300' : 'text-gray-600'}`}>Paste from Phone Clipboard</label>
            <div className="flex items-center space-x-2">
              <input 
                type="text" 
                value={isRecording ? newShortcut || "Press a key combination..." : pasteShortcut}
                readOnly
                className={`flex-1 border rounded-lg p-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 ${theme === 'dark' ? 'bg-gray-900 text-white border-gray-700 cursor-pointer' : 'bg-gray-100 text-gray-900 border-gray-300 cursor-pointer'}`}
                placeholder="Ctrl + Shift + V"
                onClick={handleStartRecording}
              />
              <button 
                onClick={isRecording ? handleSaveShortcut : handleStartRecording}
                className={`py-2 px-4 rounded-lg font-bold transition-colors ${
                  isRecording ? 'bg-green-500 text-white hover:bg-green-600' : 'bg-indigo-500 text-white hover:bg-indigo-600'
                }`}
              >
                {isRecording ? "Save" : "Edit"}
              </button>
            </div>
          </div>
        </div>
        {/* Theming */}
        <div className={`flex flex-col space-y-2 p-4 rounded-lg ${theme === 'dark' ? 'bg-gray-800' : 'bg-gray-200'}`}>
          <h3 className={`text-lg font-semibold ${theme === 'dark' ? 'text-white' : 'text-gray-900'}`}>Theme</h3>
          <p className={`text-sm ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>Switch between light and dark mode.</p>
          <div className="flex items-center space-x-2 mt-4">
            <button 
              onClick={toggleTheme}
              className={`p-2 rounded-lg transition-colors ${theme === 'dark' ? 'bg-gray-700 text-white' : 'bg-gray-300 text-gray-900'}`}
            >
              {theme === 'dark' ? <Sun size={24} /> : <Moon size={24} />}
            </button>
            <span className={`font-medium ${theme === 'dark' ? 'text-gray-300' : 'text-gray-600'}`}>
              Current Theme: {theme.charAt(0).toUpperCase() + theme.slice(1)}
            </span>
          </div>
        </div>
      </div>
    );
  }

  function Card({ icon: Icon, title, description, onClick, buttonText }) {
    return (
      <div className={`rounded-xl shadow-xl p-6 flex flex-col justify-between ${theme === 'dark' ? 'bg-gray-800 text-white' : 'bg-white text-gray-900'}`}>
        <div>
          <Icon size={48} className="text-indigo-400 mb-4" />
          <h3 className="text-xl font-bold mb-2">{title}</h3>
          <p className={`text-sm mb-4 ${theme === 'dark' ? 'text-gray-400' : 'text-gray-600'}`}>{description}</p>
        </div>
        <button
          onClick={onClick}
          className="mt-4 bg-indigo-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-indigo-600 transition-colors"
        >
          {buttonText}
        </button>
      </div>
    );
  }

  function Modal({ title, children, isOpen, onClose, theme }) {
    return (
      <AnimatePresence>
        {isOpen && (
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            className="fixed inset-0 z-50 bg-black bg-opacity-75 flex items-center justify-center p-4"
          >
            <motion.div
              initial={{ scale: 0.9, y: 50 }}
              animate={{ scale: 1, y: 0 }}
              exit={{ scale: 0.9, y: 50 }}
              className={`rounded-2xl shadow-2xl w-full max-w-xl max-h-[90vh] overflow-y-auto ${theme === 'dark' ? 'bg-gray-900 text-white' : 'bg-white text-gray-900'}`}
            >
              <div className={`flex justify-between items-center p-6 ${theme === 'dark' ? 'border-b border-gray-700' : 'border-b border-gray-300'}`}>
                <h2 className="text-2xl font-bold">{title}</h2>
                <button onClick={onClose} className={`transition-colors ${theme === 'dark' ? 'text-gray-400 hover:text-white' : 'text-gray-600 hover:text-gray-900'}`}>
                  <X size={24} />
                </button>
              </div>
              <div className="p-6">
                {children}
              </div>
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>
    );
  }
};

const rootElement = document.getElementById('root');
const root = createRoot(rootElement);

window.onload = function() {
  root.render(<App />);
};
