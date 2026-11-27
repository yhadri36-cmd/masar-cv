const MASAR_STORAGE_KEY = 'masar_cv_data_v2';

const defaultCVData = {
  lang: 'ar',
  template: 'ar-classic-ats', // ar-classic-ats | ar-photo | ar-modern-photo | en-classic-ats | en-modern-photo
  density: 'comfortable', // comfortable | compact
  photo: '',
  ar: {
    fullName: '',
    targetRole: '',
    phone: '',
    city: '',
    email: '',
    objective: '',
    education: [],
    experience: [],
    courses: [],
    skills: [],
    achievements: [],
    languages: []
  },
  en: {
    fullName: '',
    targetRole: '',
    phone: '',
    city: '',
    email: '',
    objective: '',
    education: [],
    experience: [],
    courses: [],
    skills: [],
    achievements: [],
    languages: []
  }
};

const MasarStore = {
  get() {
    try {
      const saved = localStorage.getItem(MASAR_STORAGE_KEY);
      if (!saved) return structuredClone(defaultCVData);
      return { ...structuredClone(defaultCVData), ...JSON.parse(saved) };
    } catch (e) {
      return structuredClone(defaultCVData);
    }
  },

  save(data) {
    localStorage.setItem(MASAR_STORAGE_KEY, JSON.stringify(data));
  },

  reset() {
    localStorage.removeItem(MASAR_STORAGE_KEY);
    return structuredClone(defaultCVData);
  },

  templateHasPhoto(templateId) {
    return ['ar-photo', 'ar-modern-photo', 'en-modern-photo'].includes(templateId);
  }
};
