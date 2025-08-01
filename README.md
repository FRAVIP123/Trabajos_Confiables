import React, { useState, useEffect } from 'react';
import { createRoot } from 'react-dom/client';
import { Book, GraduationCap, Laptop, Heart, Users, Mail, X, LogIn, FileUp, Trophy, Star, Facebook, Github, Mail as MailIcon, Folder, Trash, Edit } from 'lucide-react';

// Datos simulados para las categorías de trabajos
const jobsData = {
  salud: [
    { id: 1, title: 'Informe sobre Fisioterapia Respiratoria', price: 95.00, description: 'Análisis detallado de técnicas y casos clínicos en fisioterapia pulmonar.', image: 'https://placehold.co/400x250/2563eb/ffffff?text=Salud' },
    { id: 2, title: 'Ensayo: Bioética en la Medicina Moderna', price: 110.00, description: 'Exploración de los desafíos éticos que enfrenta la práctica médica contemporánea.', image: 'https://placehold.co/400x250/2563eb/ffffff?text=Salud' },
    { id: 3, title: 'Tesis: Impacto del Estrés en Enfermería', price: 150.00, description: 'Investigación sobre los efectos del estrés laboral en la salud mental de los profesionales de enfermería.', image: 'https://placehold.co/400x250/2563eb/ffffff?text=Salud' },
  ],
  tecnologia: [
    { id: 4, title: 'Proyecto: Algoritmo de Aprendizaje Automático', price: 180.00, description: 'Implementación de un modelo de machine learning para la clasificación de datos.', image: 'https://placehold.co/400x250/14b8a6/ffffff?text=Tecnología' },
    { id: 5, title: 'Análisis de Ciberseguridad en Empresas', price: 140.00, description: 'Estudio de vulnerabilidades y buenas prácticas de seguridad informática en entornos corporativos.', image: 'https://placehold.co/400x250/14b8a6/ffffff?text=Tecnología' },
    { id: 6, title: 'Monografía: Desarrollo de Apps Móviles', price: 120.00, description: 'Una guía completa sobre las fases y tecnologías para crear aplicaciones móviles nativas y multiplataforma.', image: 'https://placehold.co/400x250/14b8a6/ffffff?text=Tecnología' },
  ],
  educacion: [
    { id: 7, title: 'Plan de Estudios Innovador', price: 85.00, description: 'Diseño de un currículo basado en competencias para la educación superior.', image: 'https://placehold.co/400x250/eab308/ffffff?text=Educación' },
    { id: 8, title: 'Ensayo sobre Didáctica Moderna', price: 70.00, description: 'Exploración de nuevas metodologías de enseñanza y aprendizaje en el siglo XXI.', image: 'https://placehold.co/400x250/eab308/ffffff?text=Educación' },
    { id: 9, title: 'Investigación: Inclusión Educativa', price: 105.00, description: 'Estudio sobre las estrategias para garantizar la educación de calidad a estudiantes con necesidades especiales.', image: 'https://placehold.co/400x250/eab308/ffffff?text=Educación' },
  ],
};

// Datos simulados de usuarios para el panel de administración
const usersData = [
  { id: 1, name: 'Usuario Principal', email: 'admin@fyvip.com', role: 'Principal' },
  { id: 2, name: 'Usuario Secundario 1', email: 'secundario1@fyvip.com', role: 'Secundario' },
  { id: 3, name: 'Usuario Secundario 2', email: 'secundario2@fyvip.com', role: 'Secundario' },
];

// Historial de compras simulado para el usuario
const purchaseHistory = [
    { id: 101, jobTitle: 'Ensayo: Bioética en la Medicina Moderna', date: '2024-05-20', status: 'Entregado' },
    { id: 102, jobTitle: 'Plan de Estudios Innovador', date: '2024-06-15', status: 'En Proceso' },
];

// Componente para la barra de navegación
const Navbar = ({ scrollToSection, onLogout, userRole }) => {
  const [isOpen, setIsOpen] = useState(false);
  const toggleMenu = () => setIsOpen(!isOpen);

  return (
    <nav className="bg-white shadow-lg fixed w-full top-0 z-50 transition-all duration-300">
      <div className="container mx-auto px-6 py-4 flex justify-between items-center">
        <a href="#" className="text-2xl font-bold text-gray-900 flex items-center">
          {/* Logo "FY VIP" en SVG */}
          <svg width="32" height="32" viewBox="0 0 50 50" fill="none" xmlns="http://www.w3.org/2000/svg" className="mr-2">
            <path d="M25 0L32.744 14.8217L49.9254 18.0963L38.4627 30.6713L40.916 47.9037L25 40.5L9.08399 47.9037L11.5373 30.6713L0.0745791 18.0963L17.256 14.8217L25 0Z" fill="#1E40AF"/>
            <text x="50%" y="60%" dominantBaseline="middle" textAnchor="middle" fontSize="24" fontWeight="bold" fill="white" fontFamily="Inter">F</text>
          </svg>
          <span className="text-blue-600">Y</span> <span className="text-gray-900">VIP</span>
        </a>
        <div className="hidden md:flex items-center space-x-6">
          <a onClick={() => scrollToSection('home')} className="hover:text-blue-600 transition-colors cursor-pointer">Inicio</a>
          <a onClick={() => scrollToSection('about')} className="hover:text-blue-600 transition-colors cursor-pointer">Sobre Nosotros</a>
          <a onClick={() => scrollToSection('trabajos')} className="hover:text-blue-600 transition-colors cursor-pointer">Trabajos</a>
          <a onClick={() => scrollToSection('contact')} className="hover:text-blue-600 transition-colors cursor-pointer">Contacto</a>
          {userRole === 'principal' && <a onClick={() => scrollToSection('admin-panel')} className="hover:text-blue-600 transition-colors cursor-pointer">Panel Principal</a>}
          <button onClick={() => scrollToSection('profile')} className="px-4 py-2 bg-green-500 text-white rounded-full hover:bg-green-600 transition-colors duration-300 flex items-center">
            Mi Cuenta
          </button>
        </div>
        <button className="md:hidden text-gray-800 focus:outline-none" onClick={toggleMenu}>
          <svg className="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M4 6h16M4 12h16m-7 6h7"></path>
          </svg>
        </button>
      </div>
      {/* Menú móvil */}
      {isOpen && (
        <div className="md:hidden bg-white px-6 py-4 space-y-4 shadow-inner">
          <a onClick={() => { scrollToSection('home'); toggleMenu(); }} className="block hover:text-blue-600 cursor-pointer">Inicio</a>
          <a onClick={() => { scrollToSection('about'); toggleMenu(); }} className="block hover:text-blue-600 cursor-pointer">Sobre Nosotros</a>
          <a onClick={() => { scrollToSection('trabajos'); toggleMenu(); }} className="block hover:text-blue-600 cursor-pointer">Trabajos</a>
          <a onClick={() => { scrollToSection('contact'); toggleMenu(); }} className="block hover:text-blue-600 cursor-pointer">Contacto</a>
          {userRole === 'principal' && <a onClick={() => { scrollToSection('admin-panel'); toggleMenu(); }} className="block hover:text-blue-600 cursor-pointer">Panel Principal</a>}
          <button onClick={() => { scrollToSection('profile'); toggleMenu(); }} className="w-full text-left px-4 py-2 bg-green-500 text-white rounded-full hover:bg-green-600 transition-colors duration-300 flex items-center">
            Mi Cuenta
          </button>
        </div>
      )}
    </nav>
  );
};

// Componente para el Hero Section
const Hero = ({ scrollToSection }) => (
  <header id="home" className="pt-24 bg-gradient-to-r from-blue-600 to-cyan-500 text-white min-h-screen flex items-center">
    <div className="container mx-auto px-6 py-12 text-center animate-fadeIn">
      <h1 className="text-4xl md:text-6xl font-bold text-shadow leading-tight">
        Tus trabajos universitarios listos y a tiempo.
      </h1>
      <p className="mt-4 text-xl md:text-2xl font-light max-w-3xl mx-auto">
        Encuentra trabajos de investigación, tesis, ensayos y más, listos para tu éxito académico.
      </p>
      <button onClick={() => scrollToSection('trabajos')} className="mt-8 px-8 py-4 text-lg font-semibold bg-white text-blue-600 rounded-full shadow-lg hover:bg-gray-100 transition-all duration-300 transform hover:scale-105">
        Explorar Trabajos
      </button>
    </div>
  </header>
);

// Componente para la sección de Sobre Nosotros
const About = () => (
  <section id="about" className="py-16 bg-white">
    <div className="container mx-auto px-6 text-center">
      <h2 className="text-3xl md:text-4xl font-bold mb-6">Sobre Nosotros</h2>
      <p className="text-lg text-gray-600 max-w-3xl mx-auto">
        En UniMarket, conectamos a estudiantes que necesitan una mano con sus trabajos universitarios con profesionales y académicos de diversas áreas. Nuestra misión es facilitar el éxito académico a través de la calidad, el profesionalismo y la puntualidad. Garantizamos trabajos originales y bien estructurados para ayudarte a alcanzar tus metas.
      </p>
      <div className="mt-12 flex flex-wrap justify-center gap-8">
        <div className="flex flex-col items-center p-6 bg-gray-100 rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300">
          <Book size={48} className="text-blue-600 mb-4" />
          <h3 className="text-xl font-semibold">Calidad Garantizada</h3>
        </div>
        <div className="flex flex-col items-center p-6 bg-gray-100 rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300">
          <Laptop size={48} className="text-blue-600 mb-4" />
          <h3 className="text-xl font-semibold">Plataforma Segura</h3>
        </div>
        <div className="flex flex-col items-center p-6 bg-gray-100 rounded-xl shadow-lg hover:shadow-xl transition-shadow duration-300">
          <Heart size={48} className="text-blue-600 mb-4" />
          <h3 className="text-xl font-semibold">Soporte 24/7</h3>
        </div>
      </div>
    </div>
  </section>
);

// Componente para la sección de Trabajos
const JobsList = ({ onOpenModal, userLevel }) => {
  const [selectedCategory, setSelectedCategory] = useState('salud');
  const discountRate = userLevel >= 3 ? 0.10 : 0; // 10% de descuento si el nivel es 3 o más

  return (
    <section id="trabajos" className="py-16 bg-white">
      <div className="container mx-auto px-6">
        <h2 className="text-3xl md:text-4xl font-bold text-center mb-6">Nuestros Trabajos</h2>
        <p className="text-center text-lg text-gray-600 mb-8 max-w-2xl mx-auto">
          Explora nuestra amplia selección de trabajos universitarios por categoría.
        </p>

        {/* Barra de categorías */}
        <div className="flex flex-wrap justify-center gap-4 mb-12">
          <button onClick={() => setSelectedCategory('salud')} className={`px-6 py-2 rounded-full font-semibold transition-colors ${selectedCategory === 'salud' ? 'bg-blue-600 text-white' : 'bg-gray-200 text-gray-800 hover:bg-gray-300'}`}>
            Salud
          </button>
          <button onClick={() => setSelectedCategory('tecnologia')} className={`px-6 py-2 rounded-full font-semibold transition-colors ${selectedCategory === 'tecnologia' ? 'bg-blue-600 text-white' : 'bg-gray-200 text-gray-800 hover:bg-gray-300'}`}>
            Tecnología
          </button>
          <button onClick={() => setSelectedCategory('educacion')} className={`px-6 py-2 rounded-full font-semibold transition-colors ${selectedCategory === 'educacion' ? 'bg-blue-600 text-white' : 'bg-gray-200 text-gray-800 hover:bg-gray-300'}`}>
            Educación
          </button>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          {jobsData[selectedCategory].map((job, index) => {
            const finalPrice = job.price * (1 - discountRate);
            return (
                <div key={index} className="bg-gray-50 rounded-2xl shadow-lg hover:shadow-xl transition-shadow duration-300 overflow-hidden flex flex-col">
                  <img src={job.image} alt={`Imagen de ${job.title}`} className="w-full h-48 object-cover" />
                  <div className="p-6 flex flex-col flex-grow">
                    <h3 className="text-xl font-bold mb-2">{job.title}</h3>
                    <p className="text-gray-600 flex-grow">{job.description}</p>
                    <div className="mt-4 flex items-baseline">
                        {discountRate > 0 && (
                            <span className="text-lg text-gray-400 line-through mr-2">S/. {job.price.toFixed(2)}</span>
                        )}
                        <span className="text-2xl font-bold text-blue-600">S/. {finalPrice.toFixed(2)}</span>
                    </div>
                    {discountRate > 0 && (
                        <div className="mt-2 text-sm font-semibold text-green-600 flex items-center">
                            <Star size={16} className="mr-1" />
                            Tienes un descuento VIP del 10%!
                        </div>
                    )}
                    <button className="mt-6 w-full bg-gradient-to-r from-blue-600 to-cyan-500 text-white font-semibold py-3 px-6 rounded-full shadow-md hover:scale-105 transition-transform duration-300" onClick={() => onOpenModal('payment')}>
                      Comprar Ahora
                    </button>
                  </div>
                </div>
            );
          })}
        </div>
      </div>
    </section>
  );
};

// Componente para el Panel de Administración (solo para usuario Principal)
const AdminPanel = () => (
    <section id="admin-panel" className="py-16 bg-gray-100">
        <div className="container mx-auto px-6">
            <div className="bg-white rounded-3xl shadow-xl p-8 max-w-4xl mx-auto">
                <h2 className="text-3xl font-bold text-center mb-8 flex items-center justify-center">
                    <Users className="mr-2 text-blue-600" size={32} />
                    Panel de Administración
                </h2>
                <h3 className="text-2xl font-bold mb-4 border-b pb-2">Gestión de Usuarios</h3>
                <div className="overflow-x-auto">
                    <table className="min-w-full bg-white rounded-xl">
                        <thead>
                            <tr className="bg-gray-200 text-gray-600 uppercase text-sm leading-normal">
                                <th className="py-3 px-6 text-left">ID</th>
                                <th className="py-3 px-6 text-left">Nombre</th>
                                <th className="py-3 px-6 text-left">Email</th>
                                <th className="py-3 px-6 text-center">Rol</th>
                                <th className="py-3 px-6 text-center">Acciones</th>
                            </tr>
                        </thead>
                        <tbody className="text-gray-600 text-sm font-light">
                            {usersData.map(user => (
                                <tr key={user.id} className="border-b border-gray-200 hover:bg-gray-100">
                                    <td className="py-3 px-6 text-left whitespace-nowrap">{user.id}</td>
                                    <td className="py-3 px-6 text-left">{user.name}</td>
                                    <td className="py-3 px-6 text-left">{user.email}</td>
                                    <td className="py-3 px-6 text-center">
                                        <span className={`py-1 px-3 rounded-full text-xs font-semibold ${user.role === 'Principal' ? 'bg-blue-200 text-blue-800' : 'bg-gray-200 text-gray-800'}`}>
                                            {user.role}
                                        </span>
                                    </td>
                                    <td className="py-3 px-6 text-center">
                                        <div className="flex item-center justify-center space-x-2">
                                            <button className="text-blue-500 hover:text-blue-700">
                                                <Edit size={16} />
                                            </button>
                                            <button className="text-red-500 hover:text-red-700">
                                                <Trash size={16} />
                                            </button>
                                        </div>
                                    </td>
                                </tr>
                            ))}
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </section>
);

// Componente para la sección de Perfil de Usuario
const UserProfile = ({ userLevel, onLogout, scrollToSection, userRole }) => (
  <section id="profile" className="py-16 bg-gray-100">
    <div className="container mx-auto px-6">
      <div className="bg-white rounded-3xl shadow-xl p-8 max-w-2xl mx-auto">
        <h2 className="text-3xl font-bold text-center mb-6 flex items-center justify-center">
          <Users className="mr-2 text-blue-600" size={32} />
          Mi Cuenta
        </h2>
        <div className="text-center mb-8">
          <p className="text-xl font-semibold">Bienvenido, {userRole === 'principal' ? 'Usuario Principal' : 'Usuario Secundario'}</p>
          <div className="mt-4 flex items-center justify-center text-lg">
            <Trophy className="text-yellow-500 mr-2" size={24} />
            Tu Nivel Actual: <span className="font-bold ml-2 text-2xl">{userLevel}</span>
          </div>
          <p className="text-gray-600 mt-2">
            ¡Sigue comprando para subir de nivel y obtener más beneficios exclusivos!
          </p>
        </div>
        
        <h3 className="text-2xl font-bold mb-4 border-b pb-2">Historial de Compras</h3>
        <div className="space-y-4">
            {purchaseHistory.map(item => (
                <div key={item.id} className="p-4 bg-gray-50 rounded-xl shadow-sm flex justify-between items-center">
                    <div>
                        <p className="font-semibold text-gray-800">{item.jobTitle}</p>
                        <p className="text-sm text-gray-500">Fecha: {item.date}</p>
                    </div>
                    <span className={`px-3 py-1 text-sm font-bold rounded-full ${item.status === 'Entregado' ? 'bg-green-100 text-green-800' : 'bg-yellow-100 text-yellow-800'}`}>
                        {item.status}
                    </span>
                </div>
            ))}
        </div>
        
        <button onClick={onLogout} className="mt-8 w-full bg-red-500 text-white font-semibold py-3 px-6 rounded-full shadow-md hover:bg-red-600 transition-colors">
          Cerrar Sesión
        </button>
      </div>
    </div>
  </section>
);

// Componente para el Contacto
const Contact = () => (
  <section id="contact" className="py-16 bg-gray-100">
    <div className="container mx-auto px-6 text-center">
      <h2 className="text-3xl md:text-4xl font-bold mb-6">Contáctanos</h2>
      <p className="text-lg text-gray-600 max-w-xl mx-auto mb-8">
        Si tienes alguna pregunta o necesitas asistencia, no dudes en contactarnos.
      </p>
      <div className="flex justify-center">
        <form className="w-full max-w-xl bg-white p-8 rounded-2xl shadow-xl">
          <div className="mb-4">
            <input type="text" placeholder="Tu Nombre" className="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-600" />
          </div>
          <div className="mb-4">
            <input type="email" placeholder="Tu Email" className="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-600" />
          </div>
          <div className="mb-4">
            <textarea placeholder="Tu Mensaje" rows="4" className="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-600"></textarea>
          </div>
          <button type="submit" className="w-full btn-gradient text-white font-semibold py-3 px-6 rounded-full shadow-md">
            Enviar Mensaje
          </button>
        </form>
      </div>
    </div>
  </section>
);

// Componente para el Footer
const Footer = () => (
  <footer className="bg-gray-900 text-white py-12">
    <div className="container mx-auto px-6 text-center">
      <p>&copy; 2024 FY VIP. Todos los derechos reservados.</p>
    </div>
  </footer>
);

// Componente para el Modal genérico
const Modal = ({ children, isOpen, onClose }) => {
  if (!isOpen) return null;
  
  return (
    <div className="fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center p-4 z-[999]">
      <div className="bg-white rounded-3xl shadow-2xl p-8 max-w-md w-full relative transform transition-all duration-300 scale-100 opacity-100 animate-slideIn">
        <button className="absolute top-4 right-4 text-gray-400 hover:text-gray-600 transition-colors" onClick={onClose}>
          <X size={24} />
        </button>
        {children}
      </div>
    </div>
  );
};

// Componente para el Modal de Pago
const PaymentModal = ({ isOpen, onClose, onPaymentSuccess }) => {
  const [selectedMethod, setSelectedMethod] = useState('');
  const qrImages = {
    yape: 'https://placehold.co/400x400/6f38a5/ffffff?text=Yape+QR',
    bcp: 'https://placehold.co/400x400/d72a2a/ffffff?text=BCP+QR'
  };

  const handlePayment = () => {
    // Simulación de pago
    setTimeout(() => {
      onClose(); // Cierra el modal de pago
      onPaymentSuccess(); // Llama a la función de éxito
    }, 1000);
  };

  return (
    <Modal isOpen={isOpen} onClose={onClose}>
      <h3 className="text-2xl font-bold text-center text-gray-900 mb-6">Métodos de Pago</h3>
      <div className="flex justify-center space-x-4 mb-6">
        <button className={`payment-method-btn p-3 rounded-full shadow-md transition-colors ${selectedMethod === 'yape' ? 'bg-purple-600 text-white' : 'bg-purple-500 text-white hover:bg-purple-600'}`} onClick={() => setSelectedMethod('yape')}>
          Yape
        </button>
        <button className={`payment-method-btn p-3 rounded-full shadow-md transition-colors ${selectedMethod === 'bcp' ? 'bg-red-700 text-white' : 'bg-red-600 text-white hover:bg-red-700'}`} onClick={() => setSelectedMethod('bcp')}>
          BCP
        </button>
      </div>
      {selectedMethod && (
        <div className="bg-gray-100 p-4 rounded-xl text-center flex flex-col items-center animate-fadeIn">
          <p className="font-semibold mb-4 text-lg">Escanea el código QR para pagar</p>
          <img className="w-48 h-48 rounded-lg shadow-inner border border-gray-300" src={qrImages[selectedMethod]} alt="QR Code de Pago" />
          <p className="mt-4 text-sm text-gray-500">Luego de pagar, presiona "Confirmar Pago".</p>
          <button onClick={handlePayment} className="mt-4 w-full btn-gradient text-white font-semibold py-2 px-4 rounded-full shadow-md">
              Confirmar Pago
          </button>
        </div>
      )}
    </Modal>
  );
};

// Componente para el Modal de Subida de Archivos y Gestión de Proyectos
const UploadModal = ({ isOpen, onClose, onFileUpload }) => {
    const [file, setFile] = useState(null);

    const handleFileChange = (e) => {
        const selectedFile = e.target.files[0];
        if (selectedFile) {
            const fileType = selectedFile.type;
            const fileSize = selectedFile.size / (1024 * 1024); // Tamaño en MB
            
            const allowedTypes = ['application/pdf', 'application/vnd.openxmlformats-officedocument.wordprocessingml.document', 'application/vnd.openxmlformats-officedocument.presentationml.presentation'];
            const fileTypeMessage = allowedTypes.includes(fileType) ? null : 'Tipo de archivo no permitido (solo PDF, Word, PPTX).';
            const fileSizeMessage = fileSize > 8 ? 'El archivo excede el tamaño máximo de 8 MB.' : null;

            if (fileTypeMessage || fileSizeMessage) {
                alert(fileTypeMessage || fileSizeMessage);
                setFile(null);
            } else {
                setFile(selectedFile);
            }
        }
    };

    const handleUpload = () => {
        if (file) {
            alert(`Simulando la subida del archivo: ${file.name}`);
            onFileUpload();
            onClose();
            setFile(null);
        } else {
            alert("Por favor, selecciona un archivo primero.");
        }
    };

    return (
        <Modal isOpen={isOpen} onClose={onClose}>
            <h3 className="text-2xl font-bold text-center text-gray-900 mb-6">Gestión de Proyectos</h3>
            <p className="text-center text-gray-600 mb-6">
                Sube la rúbrica, guías o cualquier documento relevante (PDF, Word, PPTX).
            </p>
            <div className="bg-gray-100 p-6 rounded-xl space-y-4">
                <div className="flex items-center space-x-2 text-sm text-gray-500">
                    <FileUp size={18} />
                    <span>Archivos aceptados: .pdf, .docx, .pptx</span>
                </div>
                <div className="flex items-center space-x-2 text-sm text-gray-500">
                    <Star size={18} />
                    <span>Tamaño máximo: 8 MB</span>
                </div>
                <label className="w-full flex justify-center py-4 px-4 bg-white rounded-lg border-2 border-dashed border-gray-300 cursor-pointer hover:border-blue-600 transition-colors">
                    <span className="flex flex-col items-center">
                        <FileUp size={28} className="text-gray-400" />
                        <span className="mt-2 text-sm text-gray-600">
                            {file ? `Archivo seleccionado: ${file.name}` : "Seleccionar Archivo"}
                        </span>
                        <input type="file" className="hidden" onChange={handleFileChange} />
                    </span>
                </label>
            </div>
            <p className="mt-4 text-center text-sm text-gray-500">
                Tu información se almacenará en una base de datos segura (como Firestore) y tus archivos se guardarán en un servicio de almacenamiento en la nube (ej. Google Drive).
            </p>
            <button onClick={handleUpload} disabled={!file} className={`mt-8 w-full font-semibold py-3 px-6 rounded-full shadow-md transition-colors ${file ? 'btn-gradient text-white hover:scale-105' : 'bg-gray-300 text-gray-500 cursor-not-allowed'}`}>
                Subir Archivo y Confirmar
            </button>
        </Modal>
    );
};

// Componente para la pantalla de inicio de sesión
const LoginScreen = ({ onLogin }) => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleLoginAttempt = (e) => {
    e.preventDefault();
    if (
      (email === 'admin@fyvip.com' && password === 'admin123') ||
      (email === 'user@fyvip.com' && password === 'user123')
    ) {
      onLogin(email);
    } else {
      alert('Credenciales incorrectas. Intenta de nuevo.');
    }
  };

  return (
    <div className="bg-gradient-to-br from-blue-600 to-cyan-500 min-h-screen flex items-center justify-center p-4">
      <div className="bg-white rounded-3xl shadow-2xl p-8 max-w-sm w-full relative">
        <div className="flex justify-center mb-6">
          <svg width="48" height="48" viewBox="0 0 50 50" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M25 0L32.744 14.8217L49.9254 18.0963L38.4627 30.6713L40.916 47.9037L25 40.5L9.08399 47.9037L11.5373 30.6713L0.0745791 18.0963L17.256 14.8217L25 0Z" fill="#1E40AF"/>
            <text x="50%" y="60%" dominantBaseline="middle" textAnchor="middle" fontSize="28" fontWeight="bold" fill="white" fontFamily="Inter">F</text>
          </svg>
        </div>
        <h3 className="text-3xl font-bold text-center text-gray-900 mb-6">
          Bienvenido a FY VIP
        </h3>
        <p className="text-center text-gray-600 mb-6">
          Ingresa tus credenciales para acceder al sistema.
        </p>
        <form className="space-y-4" onSubmit={handleLoginAttempt}>
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1">Email</label>
            <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} placeholder="admin@fyvip.com o user@fyvip.com" className="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-600" required />
          </div>
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-1">Contraseña</label>
            <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} placeholder="admin123 o user123" className="w-full p-3 rounded-lg border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-600" required />
          </div>
          <button type="submit" className="w-full btn-gradient text-white font-semibold py-3 px-6 rounded-full shadow-md hover:scale-105 transition-transform duration-300">
            <LogIn size={18} className="inline mr-2" />
            Iniciar Sesión
          </button>
        </form>
        <div className="mt-6 text-center">
            <p className="text-gray-500 text-sm mb-4">O inicia sesión con...</p>
            <div className="flex justify-center space-x-4">
                <button className="social-btn bg-blue-700 text-white">
                    <Facebook size={24} />
                </button>
                <button className="social-btn bg-red-600 text-white">
                    <MailIcon size={24} />
                </button>
                <button className="social-btn bg-gray-800 text-white">
                    <Star size={24} />
                </button>
            </div>
            <p className="mt-4 text-xs text-gray-500">
                *Las funciones de autenticación con redes sociales son simuladas.
            </p>
        </div>
      </div>
    </div>
  );
};

// Componente principal de la aplicación
const App = () => {
  const [activeModal, setActiveModal] = useState(null); // 'payment', 'upload'
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [userLevel, setUserLevel] = useState(1);
  const [userRole, setUserRole] = useState(null); // 'principal' o 'secondary'

  const openModal = (modalType) => setActiveModal(modalType);
  const closeModal = () => setActiveModal(null);
  
  const handleLogin = (email) => {
    setIsLoggedIn(true);
    // Simular la asignación de rol basada en el email
    if (email === 'admin@fyvip.com') {
      setUserRole('principal');
    } else {
      setUserRole('secondary');
    }
  };

  const handleLogout = () => {
    setIsLoggedIn(false);
    setUserRole(null);
    setActiveModal(null);
  };
  
  const handlePaymentSuccess = () => {
      setActiveModal('upload');
  };

  const handleFileUploadSuccess = () => {
      setUserLevel(prevLevel => prevLevel + 1);
  };

  const scrollToSection = (id) => {
    const element = document.getElementById(id);
    if (element) {
      window.scrollTo({
        top: element.offsetTop - 70, // Offset para el navbar fijo
        behavior: 'smooth'
      });
    }
  };

  if (!isLoggedIn) {
      return <LoginScreen onLogin={handleLogin} />;
  }

  return (
    <div className="bg-gray-50 text-gray-800 min-h-screen">
      {/* Selector de rol simulado para demostración */}
      <div className="fixed top-2 right-2 z-[1000] p-2 bg-white rounded-lg shadow-md">
          <label htmlFor="user-role" className="text-sm font-semibold mr-2">Simular Rol:</label>
          <select id="user-role" value={userRole} onChange={(e) => setUserRole(e.target.value)} className="p-1 rounded border">
              <option value="principal">Principal</option>
              <option value="secondary">Secundario</option>
          </select>
          <button onClick={() => { setIsLoggedIn(true); }} className="ml-2 px-2 py-1 bg-green-500 text-white text-sm rounded">Login</button>
          <button onClick={handleLogout} className="ml-2 px-2 py-1 bg-red-500 text-white text-sm rounded">Logout</button>
      </div>

      <Navbar scrollToSection={scrollToSection} onLogout={handleLogout} userRole={userRole} />
      
      <main>
        <Hero scrollToSection={scrollToSection} />
        <About />
        <JobsList onOpenModal={openModal} userLevel={userLevel} />
        <Contact />
        {userRole === 'principal' && <AdminPanel />}
        <UserProfile userLevel={userLevel} onLogout={handleLogout} scrollToSection={scrollToSection} userRole={userRole} />
      </main>

      <Footer />

      {/* Modals */}
      <PaymentModal isOpen={activeModal === 'payment'} onClose={closeModal} onPaymentSuccess={handlePaymentSuccess} />
      <UploadModal isOpen={activeModal === 'upload'} onClose={closeModal} onFileUpload={handleFileUploadSuccess} />
    </div>
  );
};

export default App;
