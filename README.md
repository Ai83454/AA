import React, { useState, useEffect, useMemo } from 'react';
import { 
  UserPlus, Calendar, MessageSquare, Clock, AlertCircle, 
  CheckCircle2, Edit, Trash2, PhoneForwarded, X, Save,
  Cake, Filter, Search, Globe, Lock, MapPin, User
} from 'lucide-react';

// --- 輔助函數：日期計算 ---
const calculateDaysAgo = (dateString) => {
  if (!dateString) return 0;
  const today = new Date();
  today.setHours(0, 0, 0, 0);
  const targetDate = new Date(dateString);
  targetDate.setHours(0, 0, 0, 0);
  const diffTime = today - targetDate;
  return Math.floor(diffTime / (1000 * 60 * 60 * 24));
};

const getStatus = (lastContactDate, cycleDays) => {
  const daysAgo = calculateDaysAgo(lastContactDate);
  if (daysAgo >= cycleDays) return 'overdue';
  if (daysAgo >= cycleDays * 0.8) return 'warning'; // 達到週期的 80% 顯示警告
  return 'good';
};

const isBirthdayUpcoming = (birthdayString) => {
  if (!birthdayString) return false;
  const today = new Date();
  const [month, day] = birthdayString.split('-');
  
  const nextBirthday = new Date(today.getFullYear(), parseInt(month) - 1, parseInt(day));
  if (nextBirthday < today) {
    nextBirthday.setFullYear(today.getFullYear() + 1);
  }
  
  const diffTime = nextBirthday - today;
  const diffDays = Math.floor(diffTime / (1000 * 60 * 60 * 24));
  return diffDays <= 14; // 14天內生日
};

// --- 標準分類清單（供判斷與翻譯使用） ---
const standardCategories = [
  '親友', '同事', '客戶', '同學', '父母', '伴侶', '閨蜜', '健身友', '遊戲隊友', '讀書會成員', '動漫社團'
];

// --- 多國語言字典 ---
const translations = {
  'zh-TW': {
    title: '人際關係維護小助手', add: '新增聯絡人', total: '總聯絡人', overdue: '該聯絡了 (逾期)', warning: '即將到期 (需注意)',
    search: '搜尋姓名、分類或筆記...', allCat: '所有分類', fam: '親友', col: '同事', cli: '客戶', allStat: '所有狀態', attn: '需要關注',
    noData: '沒有找到聯絡人', noDataSub: '試著調整搜尋條件，或是點擊上方新增聯絡人！',
    edit: '編輯', del: '刪除', delConfirm: '確定要刪除這個聯絡人嗎？',
    last: '上次聯絡', daysAgo: '天前', notes: '上次聊天重點', noNotes: '無筆記', sayHi: '打聲招呼！(更新聯絡日)',
    formEdit: '編輯聯絡人', formAdd: '新增聯絡人', name: '姓名 *', cat: '分類', birth: '生日 (可選)',
    cycle: '提醒週期', date: '最後聯絡日期', formNotes: '上次聊天重點 / 筆記',
    privNotes: '私密基本資料 (僅自己可見)', privDesc: '此欄位不會顯示在卡片上，只在編輯時可見，適合記錄敏感資訊。',
    cancel: '取消', save: '儲存',
    qTitle: '聯絡了', qSub: '將最後聯絡日更新為「今天」', qNote: '更新筆記 (可選)', qBtn: '完成更新',
    adMain: '廣告版位 - 首頁底部廣告', adEdit: '廣告版位 - 編輯視窗廣告', adQuick: '廣告版位 - 快速紀錄廣告',
    statusOver: '逾期', statusWarn: '剩下', statusGood: '保持良好 (還有', statusDays: '天未聯絡', statusDays2: '天需聯絡', statusDays3: '天)',
    c7: '每 1 週 (7天)', c14: '每 2 週 (14天)', c30: '每 1 個月 (30天)', c90: '每 3 個月 (90天)', c180: '每半年 (180天)', c365: '每 1 年 (365天)',
    
    // 新增欄位
    addr: '地址', age: '年齡', gender: '性別', customCat: '自定義分類', customCatPlaceholder: '請輸入專屬分類名稱',
    genderM: '男', genderF: '女', genderO: '其他', genderP: '不便透露', yrs: '歲',
    
    // 新增關係分類
    classmate: '同學', parents: '父母', partner: '伴侶', bestie: '閨蜜', gym: '健身友', gaming: '遊戲隊友', bookclub: '讀書會成員', anime: '動漫社團', other: '其他 (自定義)'
  },
  'zh-CN': {
    title: '人际关系维护小助手', add: '新增联系人', total: '总联系人', overdue: '该联系了 (逾期)', warning: '即将到期 (需注意)',
    search: '搜索姓名、分类或笔记...', allCat: '所有分类', fam: '亲友', col: '同事', cli: '客户', allStat: '所有状态', attn: '需要关注',
    noData: '没有找到联系人', noDataSub: '试着调整搜索条件，或是点击上方新增联系人！',
    edit: '编辑', del: '删除', delConfirm: '确定要删除这个联系人吗？',
    last: '上次联系', daysAgo: '天前', notes: '上次聊天重点', noNotes: '无笔记', sayHi: '打声招呼！(更新联系日)',
    formEdit: '编辑联系人', formAdd: '新增联系人', name: '姓名 *', cat: '分类', birth: '生日 (可选)',
    cycle: '提醒周期', date: '最后联系日期', formNotes: '上次聊天重点 / 笔记',
    privNotes: '私密基本资料 (仅自己可见)', privDesc: '此字段不会显示在卡片上，只在编辑时可见，适合记录敏感信息。',
    cancel: '取消', save: '保存',
    qTitle: '联系了', qSub: '将最后联系日更新为“今天”', qNote: '更新笔记 (可选)', qBtn: '完成更新',
    adMain: '广告位 - 首页底部广告', adEdit: '广告位 - 编辑窗口广告', adQuick: '广告位 - 快速记录广告',
    statusOver: '逾期', statusWarn: '剩下', statusGood: '保持良好 (还有', statusDays: '天未联系', statusDays2: '天需联系', statusDays3: '天)',
    c7: '每 1 周 (7天)', c14: '每 2 周 (14天)', c30: '每 1 个月 (30天)', c90: '每 3 个月 (90天)', c180: '每半年 (180天)', c365: '每 1 年 (365天)',
    
    // 新增栏位
    addr: '地址', age: '年龄', gender: '性别', customCat: '自定义分类', customCatPlaceholder: '请输入专属分类名称',
    genderM: '男', genderF: '女', genderO: '其他', genderP: '不便透露', yrs: '岁',
    
    // 新增关系分类
    classmate: '同学', parents: '父母', partner: '伴侣', bestie: '闺蜜', gym: '健身友', gaming: '游戏队友', bookclub: '读书会成员', anime: '动漫社团', other: '其他 (自定义)'
  },
  'ja': {
    title: '人間関係アシスタント', add: '連絡先追加', total: '合計', overdue: '期限切れ', warning: '期限間近',
    search: '名前、カテゴリ、メモから検索...', allCat: '全カテゴリ', fam: '親戚・友人', col: '同僚', cli: '顧客', allStat: '全ステータス', attn: '要注意',
    noData: '見つかりません', noDataSub: '検索条件を変更するか、新しく追加してください。',
    edit: '編集', del: '削除', delConfirm: '削除してもよろしいですか？',
    last: '最終連絡', daysAgo: '日前', notes: '前回のメモ', noNotes: 'メモなし', sayHi: '連絡した！(日付更新)',
    formEdit: '編集', formAdd: '追加', name: '名前 *', cat: 'カテゴリ', birth: '誕生日',
    cycle: 'リマインド周期', date: '最終連絡日', formNotes: '前回のメモ',
    privNotes: '秘密の基本情報 (自分のみ)', privDesc: 'この項目はカードに表示されず、編集時のみ確認できます。',
    cancel: 'キャンセル', save: '保存',
    qTitle: '連絡しました：', qSub: '日付を今日に更新します', qNote: 'メモ更新 (任意)', qBtn: '更新完了',
    adMain: '広告枠 - ホーム画面下部', adEdit: '広告枠 - 編集ウィンドウ', adQuick: '広告枠 - クイック記録',
    statusOver: '超過', statusWarn: '残り', statusGood: '良好 (残り', statusDays: '日未連絡', statusDays2: '日', statusDays3: '日)',
    c7: '1週間', c14: '2週間', c30: '1ヶ月', c90: '3ヶ月', c180: '半年', c365: '1年',
    
    // 新增栏位
    addr: '住所', age: '年齢', gender: '性別', customCat: 'カスタムカテゴリ', customCatPlaceholder: 'カテゴリ名を入力',
    genderM: '男性', genderF: '女性', genderO: 'その他', genderP: '非公開', yrs: '歳',
    
    // 新增关系分类
    classmate: '同級生', parents: '両親', partner: 'パートナー', bestie: '親友', gym: 'ジム仲間', gaming: 'ゲーム仲間', bookclub: '読書会メンバー', anime: 'アニメサークル', other: 'その他（カスタム）'
  },
  'ko': {
    title: '인간관계 도우미', add: '연락처 추가', total: '총 연락처', overdue: '연락 필요', warning: '곧 만료',
    search: '이름, 카테고리, 메모 검색...', allCat: '모든 카테고리', fam: '가족/친구', col: '동료', cli: '고객', allStat: '모든 상태', attn: '주의 필요',
    noData: '연락처 없음', noDataSub: '검색 조건을 변경해보세요.',
    edit: '편집', del: '삭제', delConfirm: '삭제하시겠습니까?',
    last: '최근 연락', daysAgo: '일 전', notes: '채팅 메모', noNotes: '메모 없음', sayHi: '인사하기! (날짜 업데이트)',
    formEdit: '연락처 편집', formAdd: '연락처 추가', name: '이름 *', cat: '카테고리', birth: '생일 (선택)',
    cycle: '알림 주기', date: '최근 연락일', formNotes: '메모',
    privNotes: '비밀 메모 (본인만)', privDesc: '카드에 표시되지 않으며 편집 시에만 볼 수 있습니다.',
    cancel: '취소', save: '저장',
    qTitle: '연락했습니다', qSub: '날짜를 오늘로 업데이트', qNote: '메모 업데이트 (선택)', qBtn: '완료',
    adMain: '광고 - 홈 화면 하단', adEdit: '광고 - 편집 창', adQuick: '광고 - 빠른 기록 창',
    statusOver: '기한 초과', statusWarn: '남음', statusGood: '양호 (남은기간', statusDays: '일', statusDays2: '일', statusDays3: '일)',
    c7: '1주', c14: '2주', c30: '1개월', c90: '3개월', c180: '반년', c365: '1년',
    
    // 新增栏位
    addr: '주소', age: '나이', gender: '성별', customCat: '직접 입력', customCatPlaceholder: '카테고리명 입력',
    genderM: '남성', genderF: '여성', genderO: '기타', genderP: '비공개', yrs: '세',
    
    // 新增关系分类
    classmate: '동창/급우', parents: '부모님', partner: '파트너', bestie: '절친', gym: '헬스 동기', gaming: '게임 팀원', bookclub: '독서 모임 회원', anime: '애니메이션 동아리', other: '기타 (직접 입력)'
  },
  'en': {
    title: 'Relationship Keeper', add: 'Add Contact', total: 'Total', overdue: 'Overdue', warning: 'Warning',
    search: 'Search name, category, notes...', allCat: 'All Categories', fam: 'Family/Friends', col: 'Colleague', cli: 'Client', allStat: 'All Status', attn: 'Needs Attention',
    noData: 'No contacts found', noDataSub: 'Adjust search or add a new contact.',
    edit: 'Edit', del: 'Delete', delConfirm: 'Are you sure you want to delete?',
    last: 'Last Contact', daysAgo: 'days ago', notes: 'Chat Notes', noNotes: 'No notes', sayHi: 'Say Hi! (Update Date)',
    formEdit: 'Edit Contact', formAdd: 'Add Contact', name: 'Name *', cat: 'Category', birth: 'Birthday',
    cycle: 'Reminder Cycle', date: 'Last Contact Date', formNotes: 'Chat Notes',
    privNotes: 'Private Basic Info (Only you)', privDesc: 'Hidden from main cards, visible only when editing.',
    cancel: 'Cancel', save: 'Save',
    qTitle: 'Contacted', qSub: 'Update date to today', qNote: 'Update notes (Optional)', qBtn: 'Complete',
    adMain: 'Ad Slot - Home Bottom', adEdit: 'Ad Slot - Edit Modal', adQuick: 'Ad Slot - Quick Log',
    statusOver: 'Overdue', statusWarn: 'Remaining', statusGood: 'Good (Remaining', statusDays: 'days', statusDays2: 'days', statusDays3: 'days)',
    c7: '1 Week', c14: '2 Weeks', c30: '1 Month', c90: '3 Months', c180: '6 Months', c365: '1 Year',
    
    // 新增栏位
    addr: 'Address', age: 'Age', gender: 'Gender', customCat: 'Custom Category', customCatPlaceholder: 'Enter category',
    genderM: 'Male', genderF: 'Female', genderO: 'Other', genderP: 'Prefer not to say', yrs: 'yrs',
    
    // 新增关系分类
    classmate: 'Classmate', parents: 'Parents', partner: 'Partner', bestie: 'Bestie', gym: 'Gym Buddy', gaming: 'Gaming Teammate', bookclub: 'Book Club Member', anime: 'Anime Club', other: 'Other (Custom)'
  },
  'en-GB': {
    title: 'Relationship Keeper (UK)', add: 'Add Contact', total: 'Total', overdue: 'Overdue', warning: 'Warning',
    search: 'Search name, category, notes...', allCat: 'All Categories', fam: 'Family/Friends', col: 'Colleague', cli: 'Client', allStat: 'All Status', attn: 'Needs Attention',
    noData: 'No contacts found', noDataSub: 'Adjust search or add a new contact.',
    edit: 'Edit', del: 'Delete', delConfirm: 'Are you sure you want to delete?',
    last: 'Last Contact', daysAgo: 'days ago', notes: 'Chat Notes', noNotes: 'No notes', sayHi: 'Say Hi! (Update Date)',
    formEdit: 'Edit Contact', formAdd: 'Add Contact', name: 'Name *', cat: 'Category', birth: 'Birthday',
    cycle: 'Reminder Cycle', date: 'Last Contact Date', formNotes: 'Chat Notes',
    privNotes: 'Private Basic Info (Only you)', privDesc: 'Hidden from main cards, visible only when editing.',
    cancel: 'Cancel', save: 'Save',
    qTitle: 'Contacted', qSub: 'Update date to today', qNote: 'Update notes (Optional)', qBtn: 'Complete',
    adMain: 'Advert - Home Bottom', adEdit: 'Advert - Edit Modal', adQuick: 'Advert - Quick Log',
    statusOver: 'Overdue', statusWarn: 'Remaining', statusGood: 'Good (Remaining', statusDays: 'days', statusDays2: 'days', statusDays3: 'days)',
    c7: '1 Week', c14: '2 Weeks', c30: '1 Month', c90: '3 Months', c180: '6 Months', c365: '1 Year',
    
    // 新增栏位
    addr: 'Address', age: 'Age', gender: 'Gender', customCat: 'Custom Category', customCatPlaceholder: 'Enter category',
    genderM: 'Male', genderF: 'Female', genderO: 'Other', genderP: 'Prefer not to say', yrs: 'yrs',
    
    // 新增关系分类
    classmate: 'Classmate', parents: 'Parents', partner: 'Partner', bestie: 'Bestie', gym: 'Gym Buddy', gaming: 'Gaming Teammate', bookclub: 'Book Club Member', anime: 'Anime Club', other: 'Other (Custom)'
  },
  'ru': {
    title: 'Помощник по связям', add: 'Добавить', total: 'Всего', overdue: 'Просрочено', warning: 'Скоро',
    search: 'Поиск по имени, категории, заметкам...', allCat: 'Все категории', fam: 'Семья/Друзья', col: 'Коллега', cli: 'Клиент', allStat: 'Все статусы', attn: 'Внимание',
    noData: 'Не найдено', noDataSub: 'Измените поиск или добавьте контакт.',
    edit: 'Изменить', del: 'Удалить', delConfirm: 'Вы уверены, что хотите удалить?',
    last: 'Последний', daysAgo: 'дн. назад', notes: 'Заметки', noNotes: 'Нет заметок', sayHi: 'Связался! (Обновить)',
    formEdit: 'Изменить', formAdd: 'Добавить', name: 'Имя *', cat: 'Категория', birth: 'День рождения',
    cycle: 'Напоминание', date: 'Дата', formNotes: 'Заметки',
    privNotes: 'Личные данные (Только для вас)', privDesc: 'Скрыто с главных карточек, видно только при редактировании.',
    cancel: 'Отмена', save: 'Сохранить',
    qTitle: 'Связался', qSub: 'Обновить дату на сегодня', qNote: 'Заметки (необяз.)', qBtn: 'Готово',
    adMain: 'Реклама - Главная', adEdit: 'Реклама - Окно редактирования', adQuick: 'Реклама - Быстрое окно',
    statusOver: 'Просрочено', statusWarn: 'Осталось', statusGood: 'Хорошо (Осталось', statusDays: 'дн.', statusDays2: 'дн.', statusDays3: 'дн.)',
    c7: '1 нед.', c14: '2 нед.', c30: '1 мес.', c90: '3 мес.', c180: 'Полгода', c365: '1 год',
    
    // 新增栏位
    addr: 'Адрес', age: 'Возраст', gender: 'Пол', customCat: 'Своя категория', customCatPlaceholder: 'Введите название',
    genderM: 'Мужской', genderF: 'Женский', genderO: 'Другой', genderP: 'Не указан', yrs: 'лет',
    
    // 新增关系分类
    classmate: 'Одноклассник', parents: 'Родители', partner: 'Партнер', bestie: 'Лучший друг', gym: 'Напарник по залу', gaming: 'Тиммейт', bookclub: 'Книжный клуб', anime: 'Аниме клуб', other: 'Другое (Своё)'
  }
};

// --- 廣告元件 (固定在底部) ---
const AdBanner = ({ text }) => (
  <div className="w-full bg-slate-200/60 text-slate-400 text-xs py-2 px-3 text-center mt-auto border-t border-slate-300/50 flex justify-center items-center shrink-0">
    <span className="font-bold border border-slate-400 text-slate-500 px-1 rounded mr-2 text-[10px] bg-slate-100">AD</span>
    {text}
  </div>
);

// --- 預設假資料 (展示新欄位與新關係分類) ---
const initialContacts = [
  {
    id: '1',
    name: '王小明',
    category: '同學',
    birthday: '10-15',
    lastContactDate: '2025-11-10',
    lastChatNotes: '聊到他最近換了新工作，在科技業當PM，壓力有點大。下次可以問問他適應得如何。',
    privateNotes: '小明最近有房貸壓力，盡量不要約太貴的餐廳。',
    reminderCycle: 90,
    gender: 'genderM',
    age: '28',
    address: '台北市信義區信義路五段7號'
  },
  {
    id: '2',
    name: '林經理 (TechCorp)',
    category: '客戶',
    birthday: '',
    lastContactDate: '2026-05-15',
    lastChatNotes: '確認了Q3的合作意向，預計下個月需要提供初步報價單。',
    privateNotes: '林經理很重視時間觀念，下次開會提早5分鐘到。',
    reminderCycle: 30,
    gender: 'genderF',
    age: '42',
    address: '新竹科學園區研新一路'
  },
  {
    id: '3',
    name: '陳雅婷',
    category: '遊戲隊友',
    birthday: '05-28',
    lastContactDate: '2026-02-15',
    lastChatNotes: '一起負責專案A，她推薦了一家好吃的義大利麵。',
    privateNotes: '她最近在打薩爾達傳說，可以跟她聊聊這個。',
    reminderCycle: 60,
    gender: 'genderF',
    age: '25',
    address: '高雄市三民區大順二路'
  }
];

export default function App() {
  // --- 狀態管理 ---
  const [language, setLanguage] = useState(() => localStorage.getItem('relationship_lang') || 'zh-TW');
  const t = (key) => translations[language]?.[key] || translations['zh-TW'][key] || key;

  useEffect(() => {
    localStorage.setItem('relationship_lang', language);
  }, [language]);

  const [contacts, setContacts] = useState(() => {
    const saved = localStorage.getItem('relationship_contacts');
    return saved ? JSON.parse(saved) : initialContacts;
  });
  
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [isQuickLogOpen, setIsQuickLogOpen] = useState(false);
  const [editingContact, setEditingContact] = useState(null);
  const [activeContact, setActiveContact] = useState(null); 
  
  const [searchTerm, setSearchTerm] = useState('');
  const [filterCategory, setFilterCategory] = useState('全部');
  const [filterStatus, setFilterStatus] = useState('全部');

  // 分類下拉選單狀態 (當選到 'other' 時會打開自定義輸入)
  const [categoryType, setCategoryType] = useState('親友');
  const [customCategoryInput, setCustomCategoryInput] = useState('');

  // 表單狀態 (加入性別、年齡、地址、私密筆記)
  const [formData, setFormData] = useState({
    name: '', category: '親友', birthday: '',
    lastContactDate: new Date().toISOString().split('T')[0],
    lastChatNotes: '', privateNotes: '', reminderCycle: 90,
    gender: 'genderP', age: '', address: ''
  });

  const [quickLogNote, setQuickLogNote] = useState('');

  useEffect(() => {
    localStorage.setItem('relationship_contacts', JSON.stringify(contacts));
  }, [contacts]);

  // 取得不重複的所有現有分類（包含預設與自定義），供首頁篩選器使用
  const availableCategoriesForFilter = useMemo(() => {
    const list = new Set(standardCategories);
    contacts.forEach(c => {
      if (c.category) list.add(c.category);
    });
    return Array.from(list);
  }, [contacts]);

  // --- 資料處理 ---
  const filteredContacts = useMemo(() => {
    return contacts.filter(c => {
      const matchSearch = c.name.toLowerCase().includes(searchTerm.toLowerCase()) || 
                          c.category.toLowerCase().includes(searchTerm.toLowerCase()) ||
                          c.lastChatNotes.toLowerCase().includes(searchTerm.toLowerCase());
      const matchCategory = filterCategory === '全部' || c.category === filterCategory;
      const status = getStatus(c.lastContactDate, c.reminderCycle);
      const matchStatus = filterStatus === '全部' || 
                          (filterStatus === '需要關注' && (status === 'overdue' || status === 'warning'));
      return matchSearch && matchCategory && matchStatus;
    }).sort((a, b) => {
      const statusWeight = { overdue: 3, warning: 2, good: 1 };
      const statusA = statusWeight[getStatus(a.lastContactDate, a.reminderCycle)];
      const statusB = statusWeight[getStatus(b.lastContactDate, b.reminderCycle)];
      if (statusA !== statusB) return statusB - statusA;
      return calculateDaysAgo(b.lastContactDate) - calculateDaysAgo(a.lastContactDate);
    });
  }, [contacts, searchTerm, filterCategory, filterStatus]);

  const stats = useMemo(() => {
    let overdue = 0, warning = 0;
    contacts.forEach(c => {
      const status = getStatus(c.lastContactDate, c.reminderCycle);
      if (status === 'overdue') overdue++;
      if (status === 'warning') warning++;
    });
    return { overdue, warning, total: contacts.length };
  }, [contacts]);

  // --- 事件處理 ---
  const handleOpenModal = (contact = null) => {
    if (contact) {
      setEditingContact(contact);
      setFormData({ 
        name: contact.name,
        category: contact.category,
        birthday: contact.birthday || '',
        lastContactDate: contact.lastContactDate,
        lastChatNotes: contact.lastChatNotes || '',
        privateNotes: contact.privateNotes || '',
        reminderCycle: contact.reminderCycle,
        gender: contact.gender || 'genderP',
        age: contact.age || '',
        address: contact.address || ''
      });

      // 判斷該聯絡人的分類是標準分類還是自定義
      if (standardCategories.includes(contact.category)) {
        setCategoryType(contact.category);
        setCustomCategoryInput('');
      } else {
        setCategoryType('other');
        setCustomCategoryInput(contact.category);
      }
    } else {
      setEditingContact(null);
      setFormData({
        name: '', category: '親友', birthday: '',
        lastContactDate: new Date().toISOString().split('T')[0],
        lastChatNotes: '', privateNotes: '', reminderCycle: 90,
        gender: 'genderP', age: '', address: ''
      });
      setCategoryType('親友');
      setCustomCategoryInput('');
    }
    setIsModalOpen(true);
  };

  const handleCloseModal = () => {
    setIsModalOpen(false);
    setEditingContact(null);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // 決定最終分類
    const finalCategory = categoryType === 'other' 
      ? (customCategoryInput.trim() || t('other')) 
      : categoryType;

    const dataToSave = {
      ...formData,
      category: finalCategory
    };

    if (editingContact) {
      setContacts(contacts.map(c => c.id === editingContact.id ? { ...dataToSave, id: c.id } : c));
    } else {
      setContacts([...contacts, { ...dataToSave, id: Date.now().toString() }]);
    }
    handleCloseModal();
  };

  const handleDelete = (id) => {
    if (window.confirm(t('delConfirm'))) {
      setContacts(contacts.filter(c => c.id !== id));
    }
  };

  const handleOpenQuickLog = (contact) => {
    setActiveContact(contact);
    setQuickLogNote(contact.lastChatNotes);
    setIsQuickLogOpen(true);
  };

  const handleSaveQuickLog = () => {
    const today = new Date().toISOString().split('T')[0];
    setContacts(contacts.map(c => 
      c.id === activeContact.id 
        ? { ...c, lastContactDate: today, lastChatNotes: quickLogNote } 
        : c
    ));
    setIsQuickLogOpen(false);
    setActiveContact(null);
  };

  // --- UI 翻譯與樣式定義 ---
  const getCategoryTranslation = (cat) => {
    const catMap = {
      '親友': t('fam'), '同事': t('col'), '客戶': t('cli'),
      '同學': t('classmate'), '父母': t('parents'), '伴侶': t('partner'),
      '閨蜜': t('bestie'), '健身友': t('gym'), '遊戲隊友': t('gaming'),
      '讀書會成員': t('bookclub'), '動漫社團': t('anime')
    };
    return catMap[cat] || cat; // 若是自定義分類，直接顯示原本的值
  };

  const CategoryBadge = ({ category }) => {
    const styles = {
      '親友': 'bg-pink-100 text-pink-700 border-pink-200',
      '同事': 'bg-blue-100 text-blue-700 border-blue-200',
      '客戶': 'bg-purple-100 text-purple-700 border-purple-200',
      '同學': 'bg-teal-100 text-teal-700 border-teal-200',
      '父母': 'bg-rose-100 text-rose-700 border-rose-200',
      '伴侶': 'bg-amber-100 text-amber-700 border-amber-200',
      '閨蜜': 'bg-indigo-100 text-indigo-700 border-indigo-200',
      '健身友': 'bg-emerald-100 text-emerald-700 border-emerald-200',
      '遊戲隊友': 'bg-orange-100 text-orange-700 border-orange-200',
      '讀書會成員': 'bg-cyan-100 text-cyan-700 border-cyan-200',
      '動漫社團': 'bg-violet-100 text-violet-700 border-violet-200',
    };
    const currentStyle = styles[category] || 'bg-slate-100 text-slate-700 border-slate-200';

    return (
      <span className={`px-2.5 py-1 rounded-full text-xs font-medium border ${currentStyle}`}>
        {getCategoryTranslation(category)}
      </span>
    );
  };

  const StatusIndicator = ({ status, daysAgo, cycleDays }) => {
    const remainingDays = cycleDays - daysAgo;
    if (status === 'overdue') {
      return (
        <div className="flex items-center text-red-600 bg-red-50 px-2.5 py-1 rounded-md text-sm font-medium">
          <AlertCircle className="w-4 h-4 mr-1.5 shrink-0" />
          {t('statusOver')} {Math.abs(remainingDays)} {t('statusDays')}
        </div>
      );
    }
    if (status === 'warning') {
      return (
        <div className="flex items-center text-amber-600 bg-amber-50 px-2.5 py-1 rounded-md text-sm font-medium">
          <Clock className="w-4 h-4 mr-1.5 shrink-0" />
          {t('statusWarn')} {remainingDays} {t('statusDays2')}
        </div>
      );
    }
    return (
      <div className="flex items-center text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded-md text-sm font-medium">
        <CheckCircle2 className="w-4 h-4 mr-1.5 shrink-0" />
        {t('statusGood')} {remainingDays} {t('statusDays3')}
      </div>
    );
  };

  return (
    <div className="min-h-screen bg-slate-50 font-sans text-slate-800 flex flex-col">
      {/* 導覽列與標題 */}
      <header className="bg-white shadow-sm sticky top-0 z-10 shrink-0">
        <div className="max-w-5xl mx-auto px-4 py-4 sm:px-6 lg:px-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <div className="flex items-center gap-2 text-indigo-600">
            <PhoneForwarded className="w-8 h-8" />
            <h1 className="text-2xl font-bold tracking-tight text-slate-900">{t('title')}</h1>
          </div>
          
          <div className="flex items-center gap-4 w-full md:w-auto justify-between md:justify-end">
            {/* 多國語言選單 */}
            <div className="flex items-center gap-1.5 bg-slate-100 py-1.5 px-3 rounded-lg border border-slate-200">
              <Globe className="w-4 h-4 text-slate-500 animate-spin-slow" />
              <select
                value={language}
                onChange={(e) => setLanguage(e.target.value)}
                className="bg-transparent text-sm font-medium outline-none text-slate-700 border-none cursor-pointer"
              >
                <option value="zh-TW">繁體中文</option>
                <option value="zh-CN">简体中文</option>
                <option value="ja">日本語</option>
                <option value="ko">한국어</option>
                <option value="en">English (US)</option>
                <option value="en-GB">English (UK)</option>
                <option value="ru">Русский</option>
              </select>
            </div>

            <button 
              onClick={() => handleOpenModal()}
              className="flex items-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-lg font-medium transition-colors shadow-sm"
            >
              <UserPlus className="w-5 h-5" />
              <span>{t('add')}</span>
            </button>
          </div>
        </div>
      </header>

      <main className="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex-grow w-full">
        
        {/* 儀表板看板 */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
          <div className="bg-white rounded-xl shadow-sm p-6 border border-slate-100 flex items-center gap-4">
            <div className="bg-indigo-100 p-3 rounded-full text-indigo-600">
              <UserPlus className="w-6 h-6" />
            </div>
            <div>
              <p className="text-sm text-slate-500 font-medium">{t('total')}</p>
              <p className="text-2xl font-bold text-slate-900">{stats.total}</p>
            </div>
          </div>
          <div className="bg-white rounded-xl shadow-sm p-6 border border-slate-100 flex items-center gap-4">
            <div className="bg-red-100 p-3 rounded-full text-red-600">
              <AlertCircle className="w-6 h-6" />
            </div>
            <div>
              <p className="text-sm text-slate-500 font-medium">{t('overdue')}</p>
              <p className="text-2xl font-bold text-red-600">{stats.overdue}</p>
            </div>
          </div>
          <div className="bg-white rounded-xl shadow-sm p-6 border border-slate-100 flex items-center gap-4">
            <div className="bg-amber-100 p-3 rounded-full text-amber-600">
              <Clock className="w-6 h-6" />
            </div>
            <div>
              <p className="text-sm text-slate-500 font-medium">{t('warning')}</p>
              <p className="text-2xl font-bold text-amber-600">{stats.warning}</p>
            </div>
          </div>
        </div>

        {/* 篩選與搜尋區塊 */}
        <div className="bg-white p-4 rounded-xl shadow-sm border border-slate-100 mb-6 flex flex-col sm:flex-row gap-4 items-center">
          <div className="relative flex-grow w-full">
            <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
              <Search className="h-5 w-5 text-slate-400" />
            </div>
            <input
              type="text"
              placeholder={t('search')}
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
              className="block w-full pl-10 pr-3 py-2 border border-slate-200 rounded-lg focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
            />
          </div>
          <div className="flex gap-2 w-full sm:w-auto">
            <select
              value={filterCategory}
              onChange={(e) => setFilterCategory(e.target.value)}
              className="block w-full sm:w-44 py-2 px-3 border border-slate-200 bg-white rounded-lg focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm cursor-pointer"
            >
              <option value="全部">{t('allCat')}</option>
              {availableCategoriesForFilter.map(cat => (
                <option key={cat} value={cat}>{getCategoryTranslation(cat)}</option>
              ))}
            </select>
            <select
              value={filterStatus}
              onChange={(e) => setFilterStatus(e.target.value)}
              className="block w-full sm:w-40 py-2 px-3 border border-slate-200 bg-white rounded-lg focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm cursor-pointer"
            >
              <option value="全部">{t('allStat')}</option>
              <option value="需要關注">{t('attn')}</option>
            </select>
          </div>
        </div>

        {/* 聯絡人卡片列表 */}
        {filteredContacts.length === 0 ? (
          <div className="text-center py-16 bg-white rounded-xl shadow-sm border border-slate-100">
            <MessageSquare className="mx-auto h-12 w-12 text-slate-300" />
            <h3 className="mt-2 text-lg font-medium text-slate-900">{t('noData')}</h3>
            <p className="mt-1 text-slate-500">{t('noDataSub')}</p>
          </div>
        ) : (
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-12">
            {filteredContacts.map(contact => {
              const status = getStatus(contact.lastContactDate, contact.reminderCycle);
              const daysAgo = calculateDaysAgo(contact.lastContactDate);
              const hasBirthdaySoon = isBirthdayUpcoming(contact.birthday);

              return (
                <div key={contact.id} className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden hover:shadow-md transition-shadow flex flex-col justify-between">
                  <div>
                    {/* 卡片頭部 */}
                    <div className="p-5 border-b border-slate-100">
                      <div className="flex justify-between items-start mb-3">
                        <div>
                          <h3 className="text-lg font-bold text-slate-900 flex items-center gap-2">
                            {contact.name}
                            {hasBirthdaySoon && (
                              <span title="生日快到了！" className="text-pink-500 animate-pulse">
                                <Cake className="w-5 h-5" />
                              </span>
                            )}
                          </h3>
                          
                          {/* 性別與年齡小標籤 */}
                          {(contact.gender || contact.age) && (
                            <div className="flex items-center gap-1.5 mt-1 text-xs text-slate-500">
                              <User className="w-3.5 h-3.5" />
                              {contact.gender && contact.gender !== 'genderP' && (
                                <span>{t(contact.gender)}</span>
                              )}
                              {contact.gender && contact.gender !== 'genderP' && contact.age && <span>·</span>}
                              {contact.age && (
                                <span>{contact.age} {t('yrs')}</span>
                              )}
                            </div>
                          )}

                          <div className="mt-2">
                            <CategoryBadge category={contact.category} />
                          </div>
                        </div>
                        <div className="flex gap-1 text-slate-400">
                          <button onClick={() => handleOpenModal(contact)} className="p-1 hover:text-indigo-600 transition-colors" title={t('edit')}>
                            <Edit className="w-4 h-4" />
                          </button>
                          <button onClick={() => handleDelete(contact.id)} className="p-1 hover:text-red-600 transition-colors" title={t('del')}>
                            <Trash2 className="w-4 h-4" />
                          </button>
                        </div>
                      </div>
                      <StatusIndicator status={status} daysAgo={daysAgo} cycleDays={contact.reminderCycle} />
                    </div>

                    {/* 卡片內容 */}
                    <div className="p-5 text-sm text-slate-600 space-y-3">
                      
                      {/* 地址資訊 (如果有填的話) */}
                      {contact.address && (
                        <div className="flex items-start gap-2 text-slate-500 border-b border-dashed border-slate-100 pb-2">
                          <MapPin className="w-4 h-4 mt-0.5 text-slate-400 shrink-0" />
                          <span className="line-clamp-1">{contact.address}</span>
                        </div>
                      )}

                      <div className="flex items-start gap-2">
                        <Calendar className="w-4 h-4 mt-0.5 text-slate-400 shrink-0" />
                        <div>
                          <span className="text-slate-500 block text-xs mb-0.5">{t('last')}</span>
                          <span className="font-medium text-slate-800">{contact.lastContactDate}</span>
                          <span className="text-slate-400 ml-2">({daysAgo} {t('daysAgo')})</span>
                        </div>
                      </div>
                      
                      <div className="flex items-start gap-2 bg-slate-50 p-3 rounded-lg border border-slate-100">
                        <MessageSquare className="w-4 h-4 mt-0.5 text-slate-400 shrink-0" />
                        <div className="line-clamp-3 w-full">
                          <span className="text-slate-500 block text-xs mb-0.5">{t('notes')}</span>
                          <span className="text-slate-700 whitespace-pre-wrap">{contact.lastChatNotes || t('noNotes')}</span>
                        </div>
                      </div>
                    </div>
                  </div>

                  {/* 卡片底部操作 */}
                  <div className="p-4 bg-slate-50 border-t border-slate-100">
                    <button 
                      onClick={() => handleOpenQuickLog(contact)}
                      className={`w-full py-2 px-4 rounded-lg font-medium flex items-center justify-center gap-2 transition-colors ${
                        status === 'overdue' 
                          ? 'bg-red-600 hover:bg-red-700 text-white shadow-sm' 
                          : 'bg-white border border-slate-300 text-slate-700 hover:bg-slate-50'
                      }`}
                    >
                      <PhoneForwarded className="w-4 h-4" />
                      {t('sayHi')}
                    </button>
                  </div>
                </div>
              );
            })}
          </div>
        )}
      </main>

      {/* 首頁底部廣告位 */}
      <AdBanner text={t('adMain')} />

      {/* 新增/編輯 Modal */}
      {isModalOpen && (
        <div className="fixed inset-0 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4 z-50">
          <div className="bg-white rounded-2xl shadow-xl w-full max-w-lg overflow-hidden flex flex-col max-h-[90vh]">
            <div className="px-6 py-4 border-b border-slate-100 flex justify-between items-center bg-slate-50 shrink-0">
              <h2 className="text-xl font-bold text-slate-800 flex items-center gap-2">
                {editingContact ? t('formEdit') : t('formAdd')}
              </h2>
              <button onClick={handleCloseModal} className="text-slate-400 hover:text-slate-600">
                <X className="w-6 h-6" />
              </button>
            </div>
            
            <div className="overflow-y-auto p-6 flex-grow">
              <form id="contactForm" onSubmit={handleSubmit} className="space-y-4">
                
                {/* 姓名與性別 */}
                <div className="grid grid-cols-2 gap-4">
                  <div className="col-span-2 sm:col-span-1">
                    <label className="block text-sm font-medium text-slate-700 mb-1">{t('name')}</label>
                    <input
                      type="text" required
                      value={formData.name}
                      onChange={(e) => setFormData({...formData, name: e.target.value})}
                      className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none"
                    />
                  </div>
                  
                  <div className="col-span-2 sm:col-span-1">
                    <label className="block text-sm font-medium text-slate-700 mb-1">{t('gender')}</label>
                    <select
                      value={formData.gender}
                      onChange={(e) => setFormData({...formData, gender: e.target.value})}
                      className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none bg-white cursor-pointer"
                    >
                      <option value="genderP">{t('genderP')}</option>
                      <option value="genderM">{t('genderM')}</option>
                      <option value="genderF">{t('genderF')}</option>
                      <option value="genderO">{t('genderO')}</option>
                    </select>
                  </div>
                </div>

                {/* 年齡與生日 */}
                <div className="grid grid-cols-2 gap-4">
                  <div>
                    <label className="block text-sm font-medium text-slate-700 mb-1">{t('age')}</label>
                    <input
                      type="number"
                      min="0"
                      max="150"
                      value={formData.age}
                      onChange={(e) => setFormData({...formData, age: e.target.value})}
                      className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none"
                      placeholder="e.g. 25"
                    />
                  </div>

                  <div>
                    <label className="block text-sm font-medium text-slate-700 mb-1">{t('birth')}</label>
                    <input
                      type="text"
                      value={formData.birthday}
                      onChange={(e) => setFormData({...formData, birthday: e.target.value})}
                      className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none"
                      placeholder="MM-DD"
                    />
                  </div>
                </div>

                {/* 分類與自定義 */}
                <div className="bg-indigo-50/50 p-4 rounded-xl border border-indigo-100/50 space-y-3">
                  <div>
                    <label className="block text-sm font-semibold text-indigo-900 mb-1">{t('cat')}</label>
                    <select
                      value={categoryType}
                      onChange={(e) => setCategoryType(e.target.value)}
                      className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none bg-white cursor-pointer"
                    >
                      <option value="親友">{t('fam')}</option>
                      <option value="同事">{t('col')}</option>
                      <option value="客戶">{t('cli')}</option>
                      <option value="同學">{t('classmate')}</option>
                      <option value="父母">{t('parents')}</option>
                      <option value="伴侶">{t('partner')}</option>
                      <option value="閨蜜">{t('bestie')}</option>
                      <option value="健身友">{t('gym')}</option>
                      <option value="遊戲隊友">{t('gaming')}</option>
                      <option value="讀書會成員">{t('bookclub')}</option>
                      <option value="動漫社團">{t('anime')}</option>
                      <option value="other">{t('other')}</option>
                    </select>
                  </div>

                  {/* 自定義分類輸入框 */}
                  {categoryType === 'other' && (
                    <div className="animate-fade-in">
                      <label className="block text-sm font-medium text-slate-700 mb-1">{t('customCat')}</label>
                      <input
                        type="text" required
                        value={customCategoryInput}
                        onChange={(e) => setCustomCategoryInput(e.target.value)}
                        className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none bg-white"
                        placeholder={t('customCatPlaceholder')}
                      />
                    </div>
                  )}
                </div>

                {/* 地址欄位 */}
                <div>
                  <label className="block text-sm font-medium text-slate-700 mb-1">{t('addr')}</label>
                  <input
                    type="text"
                    value={formData.address}
                    onChange={(e) => setFormData({...formData, address: e.target.value})}
                    className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none"
                    placeholder="e.g. 台北市信義區..."
                  />
                </div>

                {/* 週期與聯絡日 */}
                <div className="grid grid-cols-2 gap-4">
                  <div>
                    <label className="block text-sm font-medium text-slate-700 mb-1">{t('cycle')}</label>
                    <select
                      value={formData.reminderCycle}
                      onChange={(e) => setFormData({...formData, reminderCycle: Number(e.target.value)})}
                      className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none bg-white cursor-pointer"
                    >
                      <option value={7}>{t('c7')}</option>
                      <option value={14}>{t('c14')}</option>
                      <option value={30}>{t('c30')}</option>
                      <option value={90}>{t('c90')}</option>
                      <option value={180}>{t('c180')}</option>
                      <option value={365}>{t('c365')}</option>
                    </select>
                  </div>

                  <div>
                    <label className="block text-sm font-medium text-slate-700 mb-1">{t('date')}</label>
                    <input
                      type="date" required
                      value={formData.lastContactDate}
                      onChange={(e) => setFormData({...formData, lastContactDate: e.target.value})}
                      className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none"
                    />
                  </div>
                </div>

                {/* 上次聊天筆記 */}
                <div>
                  <label className="block text-sm font-medium text-slate-700 mb-1">{t('formNotes')}</label>
                  <textarea
                    rows="3"
                    value={formData.lastChatNotes}
                    onChange={(e) => setFormData({...formData, lastChatNotes: e.target.value})}
                    className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none resize-none"
                  ></textarea>
                </div>

                {/* 私密基本資料欄位 (不在大視窗卡片顯示，只有點開此編輯框時自可見，確實保密) */}
                <div className="bg-slate-100 p-3 rounded-lg border border-slate-200">
                  <label className="text-sm font-bold text-slate-700 mb-1 flex items-center gap-1.5">
                    <Lock className="w-4 h-4 text-slate-500" /> 
                    {t('privNotes')}
                  </label>
                  <p className="text-[11px] text-slate-500 mb-2">{t('privDesc')}</p>
                  <textarea
                    rows="2"
                    value={formData.privateNotes || ''}
                    onChange={(e) => setFormData({...formData, privateNotes: e.target.value})}
                    className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none resize-none bg-white"
                  ></textarea>
                </div>
              </form>
            </div>
            
            <div className="p-4 border-t border-slate-100 bg-slate-50 shrink-0">
              <div className="flex gap-3 mb-2">
                <button
                  type="button"
                  onClick={handleCloseModal}
                  className="flex-1 px-4 py-2 bg-white border border-slate-300 text-slate-700 rounded-lg hover:bg-slate-50 font-medium transition-colors"
                >
                  {t('cancel')}
                </button>
                <button
                  type="submit" form="contactForm"
                  className="flex-1 px-4 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 font-medium flex justify-center items-center gap-2 transition-colors"
                >
                  <Save className="w-4 h-4" />
                  {t('save')}
                </button>
              </div>
            </div>

            {/* 編輯視窗底部廣告位 */}
            <AdBanner text={t('adEdit')} />
          </div>
        </div>
      )}

      {/* 快速紀錄 (打聲招呼) Modal */}
      {isQuickLogOpen && activeContact && (
        <div className="fixed inset-0 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4 z-50">
          <div className="bg-white rounded-2xl shadow-xl w-full max-w-sm overflow-hidden flex flex-col">
            <div className="p-6 pb-4">
              <div className="flex justify-center mb-4">
                <div className="bg-indigo-100 p-3 rounded-full text-indigo-600 animate-bounce">
                  <PhoneForwarded className="w-8 h-8" />
                </div>
              </div>
              <h2 className="text-center text-xl font-bold text-slate-900 mb-1">{t('qTitle')} {activeContact.name}！</h2>
              <p className="text-center text-slate-500 text-sm mb-6">{t('qSub')}</p>
              
              <div className="mb-6">
                <label className="block text-sm font-medium text-slate-700 mb-2">{t('qNote')}</label>
                <textarea
                  rows="4"
                  value={quickLogNote}
                  onChange={(e) => setQuickLogNote(e.target.value)}
                  className="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 outline-none resize-none"
                ></textarea>
              </div>

              <div className="flex gap-3">
                <button
                  onClick={() => { setIsQuickLogOpen(false); setActiveContact(null); }}
                  className="flex-1 px-4 py-2 bg-white border border-slate-300 text-slate-700 rounded-lg hover:bg-slate-50 font-medium transition-colors"
                >
                  {t('cancel')}
                </button>
                <button
                  onClick={handleSaveQuickLog}
                  className="flex-1 px-4 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 font-medium transition-colors flex justify-center items-center gap-2"
                >
                  <CheckCircle2 className="w-4 h-4" />
                  {t('qBtn')}
                </button>
              </div>
            </div>

            {/* 快速紀錄底部廣告位 */}
            <AdBanner text={t('adQuick')} />
          </div>
        </div>
      )}

    </div>
  );
}
