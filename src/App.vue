<template>
  <div class="main-container">
    <!-- 动态星空背景 -->
    <div class="star-bg"></div>
    <div class="star-bg-pulse"></div>
    <!-- 动态粒子背景 -->
    <div ref="particleContainer" class="particle-bg"></div>
    <!-- 3D装饰几何体 -->
    <div ref="decorContainer" class="decor-bg"></div>
    <!-- 光束效果 -->
    <div class="beam-effect">
      <div class="beam beam-1 animate-glow"></div>
      <div class="beam beam-2 animate-glow-delayed"></div>
      <div class="beam beam-3 animate-glow"></div>
    </div>
    <!-- 导航栏 -->
    <nav class="navbar">
      <div class="navbar-inner">
        <div class="navbar-title">
          Love Space
        </div>
        <div class="navbar-menu">
          <button 
            class="nav-btn" 
            :class="{ 'nav-btn-active': currentPage === 'home' }"
            @click="currentPage = 'home'">
            首页
          </button>
          <button 
            class="nav-btn"
            :class="{ 'nav-btn-active': currentPage === 'album' }"
            @click="currentPage = 'album'">
            相册
          </button>
          <button 
            class="nav-btn"
            :class="{ 'nav-btn-active': currentPage === 'diary' }"
            @click="currentPage = 'diary'">
            日记
          </button>
          <button 
            class="nav-btn"
            :class="{ 'nav-btn-active': currentPage === 'message' }"
            @click="currentPage = 'message'">
            留言
          </button>
        </div>
      </div>
    </nav>

    <!-- 首页内容 -->
    <div v-if="currentPage === 'home'" class="page-content">
      <!-- 相恋时间展示 -->
      <div class="love-timer-section">
        <div class="love-timer-card">
          <div class="avatars-container">
            <img :src="avatars.avatar1" alt="头像1" class="avatar avatar-left"/>
            <div class="heart-between">
              <span class="heart-icon">💕</span>
            </div>
            <img :src="avatars.avatar2" alt="头像2" class="avatar avatar-right"/>
          </div>
          <div class="love-timer-info">
            <p class="love-timer-label">我们在一起已经</p>
            <div class="love-timer-display">
              <span class="timer-number">{{ loveTime.years }}</span>
              <span class="timer-unit">年</span>
              <span class="timer-number">{{ loveTime.months }}</span>
              <span class="timer-unit">月</span>
              <span class="timer-number">{{ loveTime.days }}</span>
              <span class="timer-unit">天</span>
            </div>
            <p class="love-timer-days">{{ loveTime.totalDays }} 天</p>
          </div>
        </div>
      </div>
      <!-- Hero区域 -->
      <div class="hero-section">
        <div class="hero-inner">
          <div class="hero-content">
            <h1 class="hero-title">
              记录我们的甜蜜时光
            </h1>
            <p class="hero-desc">在这里，每一刻都值得被铭记，每一天都充满爱的回忆</p>
            <button class="hero-btn" @click="startRecording">
              开始记录
            </button>
          </div>
          <div class="hero-img-wrap">
            <img :src="img8"
              class="hero-img"
              alt="恋爱空间"/>
          </div>
        </div>
      </div>
      <!-- 内容卡片区域 -->
      <div class="memory-cards">
        <div v-for="(item, index) in memoryCards"
          :key="index"
          class="memory-card"
          :class="{'memory-card-offset': index % 2 === 0}">
          <img :src="item.image" :alt="item.title" class="memory-img"/>
          <h3 class="memory-title">{{ item.title }}</h3>
          <p class="memory-desc">{{ item.description }}</p>
          <div class="memory-footer">
            <span class="memory-date">{{ item.date }}</span>
            <i class="fas fa-heart memory-heart"></i>
          </div>
        </div>
      </div>
    </div>

    <!-- 相册页面 -->
    <div v-if="currentPage === 'album'" class="page-content">
      <div class="page-header">
        <h1 class="page-title">我们的相册</h1>
        <p class="page-subtitle">珍藏每一个美好瞬间</p>
      </div>
      <div class="album-controls">
        <button class="album-btn" @click="showAddPhotoForm = !showAddPhotoForm">
          <span>+</span> 添加照片
        </button>
        <button class="album-btn" @click="showCategoryGallery = !showCategoryGallery">
          📁 分类图库
        </button>
      </div>
      
      <!-- 添加照片表单 -->
      <div v-if="showAddPhotoForm" class="add-photo-form-card">
        <h3 class="form-title">添加新照片</h3>
        <form @submit.prevent="addPhoto" class="photo-form">
          <input 
            v-model="newPhoto.title"
            type="text" 
            placeholder="照片标题" 
            class="form-input"
            required/>
          <input 
            v-model="newPhoto.url"
            type="url" 
            placeholder="照片链接 (URL)" 
            class="form-input"
            required/>
          <select v-model="newPhoto.category" class="form-input" required>
            <option value="">选择分类</option>
            <option v-for="cat in photoCategories" :key="cat" :value="cat">{{ cat }}</option>
          </select>
          <input 
            v-model="newPhoto.date"
            type="date" 
            class="form-input"
            required/>
          <div class="form-actions">
            <button type="submit" class="form-submit-btn">添加照片</button>
            <button type="button" class="form-cancel-btn" @click="showAddPhotoForm = false">取消</button>
          </div>
        </form>
      </div>

      <!-- 分类图库 -->
      <div v-if="showCategoryGallery" class="category-gallery">
        <div class="category-list">
          <button 
            v-for="cat in photoCategories" 
            :key="cat"
            class="category-btn"
            :class="{ 'category-btn-active': selectedCategory === cat }"
            @click="selectedCategory = selectedCategory === cat ? '' : cat">
            {{ cat }}
          </button>
          <button 
            class="category-btn"
            :class="{ 'category-btn-active': selectedCategory === '' }"
            @click="selectedCategory = ''">
            全部
          </button>
        </div>
      </div>

      <!-- 照片网格 -->
      <div class="album-grid">
        <div 
          v-for="(photo, index) in filteredPhotos" 
          :key="index"
          class="album-item"
          @click="selectedPhoto = photo">
          <img :src="photo.url" :alt="photo.title" class="album-img"/>
          <div class="album-overlay">
            <h3 class="album-item-title">{{ photo.title }}</h3>
            <p class="album-item-date">{{ photo.date }}</p>
            <span class="album-item-category">{{ photo.category }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 日记页面 -->
    <div v-if="currentPage === 'diary'" class="page-content">
      <div class="page-header">
        <h1 class="page-title">我们的日记</h1>
        <p class="page-subtitle">记录每一天的点点滴滴</p>
      </div>
      <div class="diary-controls">
        <button class="diary-btn" @click="showAddDiaryForm = !showAddDiaryForm">
          <span>✍️</span> 写日记
        </button>
      </div>

      <!-- 写日记表单 -->
      <div v-if="showAddDiaryForm" class="add-diary-form-card">
        <h3 class="form-title">写新日记</h3>
        <form @submit.prevent="addDiary" class="diary-form">
          <input 
            v-model="newDiary.title"
            type="text" 
            placeholder="日记标题" 
            class="form-input"
            required/>
          <textarea 
            v-model="newDiary.content"
            placeholder="写下今天的故事..." 
            class="form-textarea"
            rows="6"
            required></textarea>
          <div class="form-row">
            <select v-model="newDiary.mood" class="form-input form-select">
              <option value="">选择心情</option>
              <option value="😊 开心">😊 开心</option>
              <option value="💕 思念">💕 思念</option>
              <option value="☕ 温暖">☕ 温暖</option>
              <option value="💓 心动">💓 心动</option>
              <option value="🍳 温馨">🍳 温馨</option>
              <option value="😄 兴奋">😄 兴奋</option>
              <option value="😌 平静">😌 平静</option>
              <option value="🥰 甜蜜">🥰 甜蜜</option>
            </select>
            <select v-model="newDiary.weather" class="form-input form-select">
              <option value="">选择天气</option>
              <option value="☀️ 晴天">☀️ 晴天</option>
              <option value="🌙 夜晚">🌙 夜晚</option>
              <option value="🌧️ 雨天">🌧️ 雨天</option>
              <option value="🌸 春天">🌸 春天</option>
              <option value="🌤️ 多云">🌤️ 多云</option>
              <option value="❄️ 雪天">❄️ 雪天</option>
              <option value="🌪️ 大风">🌪️ 大风</option>
            </select>
          </div>
          <input 
            v-model="newDiary.date"
            type="date" 
            class="form-input"
            required/>
          <div class="form-actions">
            <button type="submit" class="form-submit-btn">保存日记</button>
            <button type="button" class="form-cancel-btn" @click="showAddDiaryForm = false">取消</button>
          </div>
        </form>
      </div>

      <!-- 日记列表 -->
      <div class="diary-list">
        <div 
          v-for="(entry, index) in diaryEntries" 
          :key="index"
          class="diary-card">
          <div class="diary-header">
            <h3 class="diary-title">{{ entry.title }}</h3>
            <span class="diary-date">{{ entry.date }}</span>
          </div>
          <p class="diary-content">{{ entry.content }}</p>
          <div class="diary-footer">
            <span class="diary-mood">{{ entry.mood }}</span>
            <span class="diary-weather">{{ entry.weather }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 留言页面 -->
    <div v-if="currentPage === 'message'" class="page-content">
      <div class="page-header">
        <h1 class="page-title">留言板</h1>
        <p class="page-subtitle">留下你想说的话</p>
      </div>
      <div class="message-container">
        <div class="message-form-card">
          <h3 class="form-title">写留言</h3>
          <form @submit.prevent="addMessage" class="message-form">
            <input 
              v-model="newMessage.name"
              type="text" 
              placeholder="你的名字" 
              class="form-input"
              required/>
            <textarea 
              v-model="newMessage.content"
              placeholder="写下你想说的话..." 
              class="form-textarea"
              rows="4"
              required></textarea>
            <button type="submit" class="form-submit-btn">提交留言</button>
          </form>
        </div>
        <div class="message-list">
          <div 
            v-for="(msg, index) in messages" 
            :key="index"
            class="message-card">
            <div class="message-header">
              <span class="message-name">{{ msg.name }}</span>
              <span class="message-time">{{ msg.time }}</span>
            </div>
            <p class="message-text">{{ msg.content }}</p>
          </div>
        </div>
      </div>
    </div>
    <!-- 底部装饰波浪 -->
    <div class="wave-container">
      <div class="wave"></div>
      <div class="wave wave2"></div>
      <div class="wave wave3"></div>
    </div>
  </div>
</template>
<script setup lang="ts">
import { ref, onMounted, computed } from 'vue';
// 导入图片 - Vite 会自动处理图片导入并返回 URL
// @ts-ignore - Vite 会处理图片导入
import cjlogo from './assets/cjlogo.jpg';
// @ts-ignore
import lhlogo from './assets/lhlogo.jpg';
// @ts-ignore
import img1 from './assets/img/1.jpg';
// @ts-ignore
import img2 from './assets/img/2.jpg';
// @ts-ignore
import img3 from './assets/img/3.jpg';
// @ts-ignore
import img4 from './assets/img/4.jpg';
// @ts-ignore
import img5 from './assets/img/5.jpg';
// @ts-ignore
import img6 from './assets/img/6.jpg';
// @ts-ignore
import img7 from './assets/img/7.jpg';
// @ts-ignore
import img8 from './assets/img/8.jpg';
// @ts-ignore
import img9 from './assets/img/9.jpg';


const particleContainer = ref<HTMLElement | null>(null);
const decorContainer = ref<HTMLElement | null>(null);
const currentPage = ref('home');
const selectedPhoto = ref(null);

// 头像数据
const avatars = ref({
  avatar1: cjlogo,
  avatar2: lhlogo
});

// 相恋开始日期（可以修改）
const loveStartDate = ref('2023-05-19');

// 计算相恋时间
const loveTime = computed(() => {
  const start = new Date(loveStartDate.value);
  const now = new Date();
  
  // 设置时间为当天的开始（00:00:00），避免时间差异影响天数计算
  start.setHours(0, 0, 0, 0);
  now.setHours(0, 0, 0, 0);
  
  const diffTime = now.getTime() - start.getTime();
  const diffDays = Math.floor(diffTime / (1000 * 60 * 60 * 24));
  
  // 计算年数
  let years = now.getFullYear() - start.getFullYear();
  let months = now.getMonth() - start.getMonth();
  let days = now.getDate() - start.getDate();
  
  // 如果天数小于0，需要从月份借
  if (days < 0) {
    months--;
    // 获取上个月的天数
    const lastMonth = new Date(now.getFullYear(), now.getMonth(), 0);
    days += lastMonth.getDate();
  }
  
  // 如果月份小于0，需要从年份借
  if (months < 0) {
    years--;
    months += 12;
  }
  
  return {
    years,
    months,
    days,
    totalDays: diffDays
  };
});

// 首页记忆卡片
const memoryCards = ref([
{
title: '浪漫晚餐',
description: '与你共度的每个夜晚都如此美好，烛光晚餐中的温柔时光永远铭记于心',
date: '2024-02-14',
image: img2
},
{
title: '海边漫步',
description: '漫步在金色的沙滩上，听着海浪声，牵着你的手看日落',
date: '2024-02-10',
image: img3
},
{
title: '旅行时光',
description: '和你一起探索世界的每一个角落，留下我们的足迹',
date: '2024-01-25',
image: img7
}
]);

// 相册照片数据
const albumPhotos = ref([
  { title: '第一次约会', date: '2024-01-15', url: img5, category: '约会' },
  { title: '情人节', date: '2024-02-14', url: img6, category: '节日' },
  { title: '海边日落', date: '2024-02-20', url: img7, category: '旅行' },
  { title: '樱花季', date: '2024-03-10', url: img8, category: '旅行' },
  { title: '咖啡时光', date: '2024-03-18', url: img9, category: '日常' },
  { title: '星空下', date: '2024-03-25', url: img1, category: '约会' },
  { title: '游乐园', date: '2024-04-01', url: img2, category: '约会' },
  { title: '野餐', date: '2024-04-08', url: img3, category: '日常' },
  { title: '电影之夜', date: '2024-04-15', url: img4, category: '约会' }
]);

// 相册相关状态
const showAddPhotoForm = ref(false);
const showCategoryGallery = ref(false);
const selectedCategory = ref('');
const photoCategories = ref(['约会', '旅行', '节日', '日常', '美食', '其他']);

// 新照片表单
const newPhoto = ref({
  title: '',
  url: '',
  category: '',
  date: new Date().toISOString().split('T')[0]
});

// 添加照片
const addPhoto = () => {
  if (newPhoto.value.title && newPhoto.value.url && newPhoto.value.category) {
    albumPhotos.value.unshift({
      title: newPhoto.value.title,
      url: newPhoto.value.url,
      category: newPhoto.value.category,
      date: newPhoto.value.date
    });
    // 如果分类不存在，添加到分类列表
    if (!photoCategories.value.includes(newPhoto.value.category)) {
      photoCategories.value.push(newPhoto.value.category);
    }
    // 重置表单
    newPhoto.value = {
      title: '',
      url: '',
      category: '',
      date: new Date().toISOString().split('T')[0]
    };
    showAddPhotoForm.value = false;
  }
};

// 过滤照片（按分类）
const filteredPhotos = computed(() => {
  if (!selectedCategory.value) {
    return albumPhotos.value;
  }
  return albumPhotos.value.filter(photo => photo.category === selectedCategory.value);
});

// 日记数据
const diaryEntries = ref([
  {
    title: '今天是个特别的日子',
    date: '2024-04-20',
    content: '今天我们一起去了那个一直想去的地方，虽然路上有点累，但是看到你开心的笑容，一切都值得了。和你在一起的每一天都是那么美好，希望我们能一直这样走下去。',
    mood: '😊 开心',
    weather: '☀️ 晴天'
  },
  {
    title: '想念你的夜晚',
    date: '2024-04-18',
    content: '夜深了，躺在床上翻看我们的照片，每一张都记录着美好的回忆。虽然今天没有见面，但是心里满满的都是你。期待明天的见面，想和你分享今天发生的所有事情。',
    mood: '💕 思念',
    weather: '🌙 夜晚'
  },
  {
    title: '雨天的温暖',
    date: '2024-04-15',
    content: '今天下起了小雨，我们躲在咖啡店里，你点了一杯热巧克力，我点了一杯拿铁。窗外的雨声和店里的音乐交织在一起，我们聊着天，时间仿佛静止了。这样的时光，简单却珍贵。',
    mood: '☕ 温暖',
    weather: '🌧️ 雨天'
  },
  {
    title: '第一次牵手',
    date: '2024-04-10',
    content: '还记得第一次牵你的手，心跳得好快，手心都在冒汗。你笑着说我的手好暖，那一刻我觉得自己是世界上最幸福的人。虽然已经过去很久了，但是每次想起还是会心跳加速。',
    mood: '💓 心动',
    weather: '🌸 春天'
  },
  {
    title: '一起做饭',
    date: '2024-04-05',
    content: '今天我们一起做了晚餐，虽然我切菜切得不好，你炒菜的时候还差点把厨房点着，但是最后做出来的菜却意外地好吃。看着你满足地吃着，我觉得这就是家的感觉。',
    mood: '🍳 温馨',
    weather: '🌤️ 多云'
  }
]);

// 留言数据
const messages = ref([
  {
    name: '小可爱',
    content: '希望你们一直幸福下去！💕',
    time: '2024-04-20 14:30'
  },
  {
    name: '朋友A',
    content: '看到你们的照片，真的好羡慕啊！要一直这么甜蜜哦~',
    time: '2024-04-19 10:15'
  },
  {
    name: '路人甲',
    content: '这个网站做得真好看，祝福你们！',
    time: '2024-04-18 16:45'
  },
  {
    name: '闺蜜',
    content: '要一直记录下去哦，这些都是最珍贵的回忆！',
    time: '2024-04-17 20:20'
  }
]);

// 新留言表单
const newMessage = ref({
  name: '',
  content: ''
});

// 添加留言
const addMessage = () => {
  if (newMessage.value.name && newMessage.value.content) {
    const now = new Date();
    const timeStr = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')} ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    messages.value.unshift({
      name: newMessage.value.name,
      content: newMessage.value.content,
      time: timeStr
    });
    newMessage.value.name = '';
    newMessage.value.content = '';
  }
};

// 日记相关状态
const showAddDiaryForm = ref(false);

// 新日记表单
const newDiary = ref({
  title: '',
  content: '',
  mood: '',
  weather: '',
  date: new Date().toISOString().split('T')[0]
});

// 添加日记
const addDiary = () => {
  if (newDiary.value.title && newDiary.value.content && newDiary.value.date) {
    diaryEntries.value.unshift({
      title: newDiary.value.title,
      content: newDiary.value.content,
      mood: newDiary.value.mood || '😊 开心',
      weather: newDiary.value.weather || '☀️ 晴天',
      date: newDiary.value.date
    });
    // 重置表单
    newDiary.value = {
      title: '',
      content: '',
      mood: '',
      weather: '',
      date: new Date().toISOString().split('T')[0]
    };
    showAddDiaryForm.value = false;
  }
};

// 开始记录功能
const startRecording = () => {
  // 显示一个选择菜单，让用户选择要记录什么
  const options = ['写日记', '添加照片', '写留言'];
  // 这里可以显示一个模态框或者直接跳转
  // 为了简单，我们直接跳转到日记页面并打开写日记表单
  currentPage.value = 'diary';
  showAddDiaryForm.value = true;
  // 滚动到顶部
  window.scrollTo({ top: 0, behavior: 'smooth' });
};
onMounted(() => {
  // 调试：在控制台输出图片路径
  console.log('图片路径检查:', {
    cjlogo,
    lhlogo,
    img1,
    img2,
    img3,
    img4,
    img5,
    img6,
    img7,
    img8,
    img9
  });
  
if (!particleContainer.value || !decorContainer.value) return;
// 3D装饰几何体动画
const decorCanvas = document.createElement('canvas');
decorCanvas.style.position = 'absolute';
decorCanvas.style.top = '0';
decorCanvas.style.left = '0';
decorCanvas.style.width = '100%';
decorCanvas.style.height = '100%';
decorContainer.value.appendChild(decorCanvas);
const decorCtx = decorCanvas.getContext('2d');
if (!decorCtx) return;
function createHearts() {
const hearts: Array<{x: number; y: number; size: number; rotation: number; speed: number}> = [];
for (let i = 0; i < 15; i++) {
hearts.push({
x: Math.random() * decorCanvas.width,
y: Math.random() * decorCanvas.height,
size: 10 + Math.random() * 20,
rotation: Math.random() * Math.PI * 2,
speed: 0.5 + Math.random() * 1
});
}
return hearts;
}
function drawHeart(ctx: CanvasRenderingContext2D, x: number, y: number, size: number, rotation: number) {
ctx.save();
ctx.translate(x, y);
ctx.rotate(rotation);
ctx.beginPath();
ctx.moveTo(0, size);
ctx.bezierCurveTo(size, -size, size * 3, size, 0, size * 3);
ctx.bezierCurveTo(-size * 3, size, -size, -size, 0, size);
const gradient = ctx.createLinearGradient(0, 0, size * 3, size * 3);
gradient.addColorStop(0, 'rgba(255, 192, 203, 0.6)');
gradient.addColorStop(1, 'rgba(255, 105, 180, 0.6)');
ctx.fillStyle = gradient;
ctx.fill();
ctx.restore();
}
const hearts = createHearts();
function animateHearts() {
decorCtx.clearRect(0, 0, decorCanvas.width, decorCanvas.height);
hearts.forEach(heart => {
drawHeart(decorCtx, heart.x, heart.y, heart.size, heart.rotation);
heart.y -= heart.speed;
heart.rotation += 0.02;
if (heart.y + heart.size < 0) {
heart.y = decorCanvas.height + heart.size;
heart.x = Math.random() * decorCanvas.width;
}
});
requestAnimationFrame(animateHearts);
}
decorCanvas.width = window.innerWidth;
decorCanvas.height = window.innerHeight;
animateHearts();
// 原有的粒子动画
const canvas = document.createElement('canvas');
canvas.style.position = 'absolute';
canvas.style.top = '0';
canvas.style.left = '0';
canvas.style.width = '100%';
canvas.style.height = '100%';
particleContainer.value.appendChild(canvas);
const ctx = canvas.getContext('2d');
if (!ctx) return;
const particles: Array<{x: number; y: number; speed: number; size: number}> = [];
function resize() {
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
}
function createParticle() {
return {
x: Math.random() * canvas.width,
y: Math.random() * canvas.height,
speed: 0.5 + Math.random() * 1,
size: 1 + Math.random() * 2
};
}
function initParticles() {
for (let i = 0; i < 100; i++) {
particles.push(createParticle());
}
}
function drawParticles() {
ctx.clearRect(0, 0, canvas.width, canvas.height);
ctx.fillStyle = 'rgba(255, 255, 255, 0.5)';
particles.forEach(particle => {
ctx.beginPath();
ctx.arc(particle.x, particle.y, particle.size, 0, Math.PI * 2);
ctx.fill();
particle.y -= particle.speed;
if (particle.y < 0) {
particle.y = canvas.height;
particle.x = Math.random() * canvas.width;
}
});
requestAnimationFrame(drawParticles);
}
window.addEventListener('resize', resize);
resize();
initParticles();
drawParticles();
});
</script>
<style scoped>
.main-container {
  min-height: 100vh;
  overflow: hidden;
  position: relative;
  perspective: 1000px;
  width: 100%;
}
.star-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle at center, #1a0b2e 0%, #000 100%);
  z-index: 0;
}
.star-bg-pulse {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle at center, rgba(255,192,203,0.1) 0%, transparent 100%);
  animation: pulse 4s ease-in-out infinite;
  z-index: 0;
}
.particle-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
}
.decor-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
  overflow: hidden;
}
.beam-effect {
  position: absolute;
  inset: 0;
  z-index: 0;
}
.beam {
  position: absolute;
  top: 0;
  width: 1px;
  height: 100%;
  background: linear-gradient(to bottom, transparent, rgba(255,192,203,0.3) 50%, transparent);
}
.beam-1 { left: 25%; background: linear-gradient(to bottom, transparent, rgba(236,72,153,0.3) 50%, transparent); }
.beam-2 { left: 50%; background: linear-gradient(to bottom, transparent, rgba(168,85,247,0.3) 50%, transparent); }
.beam-3 { left: 75%; background: linear-gradient(to bottom, transparent, rgba(236,72,153,0.3) 50%, transparent); }

.navbar {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 50;
  background: rgba(0,0,0,0.1);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(168,85,247,0.3);
  box-shadow: 0 4px 30px rgba(255,192,203,0.3);
}
.navbar-inner {
  width: 100%;
  padding: 0 1.5rem;
  height: 4rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.navbar-title {
  font-size: 2rem;
  font-weight: bold;
  background: linear-gradient(to right, #ec4899, #a855f7);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  color: transparent;
}
.navbar-menu {
  display: flex;
  gap: 2rem;
}
.nav-btn {
  color: #fff;
  background: none;
  border: none;
  font-size: 1rem;
  border-radius: 9999px;
  padding: 0.5em 1.5em;
  cursor: pointer;
  transition: color 0.2s;
}
.nav-btn:hover {
  color: #ec4899;
}
.nav-btn-active {
  color: #ec4899;
  background: rgba(236, 72, 153, 0.1);
  border: 1px solid rgba(236, 72, 153, 0.3);
}
.hero-section {
  position: relative;
  padding-top: 7rem;
  padding-bottom: 5rem;
  padding-left: 1.5rem;
  padding-right: 1.5rem;
  perspective: 1000px;
  width: 100%;
}
.hero-inner {
  width: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  align-items: center;
  transform-style: preserve-3d;
}
.hero-content {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}
.hero-title {
  font-size: 3rem;
  font-weight: bold;
  background: linear-gradient(to right, #ec4899, #a855f7);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  color: transparent;
}
.hero-desc {
  color: #d1d5db;
  font-size: 1.125rem;
}
.hero-btn {
  padding: 0.75em 2em;
  background: linear-gradient(to right, #ec4899, #a855f7);
  color: #fff;
  border: none;
  border-radius: 9999px;
  font-size: 1rem;
  cursor: pointer;
  transition: opacity 0.2s;
}
.hero-btn:hover {
  opacity: 0.9;
  transform: scale(1.05);
}
.hero-img-wrap {
  position: relative;
}
.hero-img {
  border-radius: 0.75rem;
  box-shadow: 0 8px 40px rgba(0,0,0,0.3);
  transition: transform 0.5s;
  width: 100%;
  height: auto;
  max-width: 90%;
  display: block;
  object-fit: cover;
}
.hero-img:hover {
  transform: scale(1.05);
}
.memory-cards {
  width: 100%;
  padding: 5rem 1.5rem;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}
.memory-card {
  position: relative;
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(6px);
  border-radius: 1rem;
  padding: 1rem;
  border: 1px solid rgba(255,255,255,0.1);
  box-shadow: 0 4px 30px rgba(0,0,0,0.1), 0 0 20px rgba(255,182,193,0.3), 0 0 40px rgba(255,105,180,0.2);
  animation: cardFloat 3s ease-in-out infinite;
  transform-style: preserve-3d;
  transition: transform 0.5s;
}
.memory-card:hover {
  transform: scale(1.05);
}
.memory-card-offset {
  transform: translateY(2rem);
}
.memory-img {
  width: 100%;
  height: 12rem;
  object-fit: cover;
  border-radius: 0.75rem;
  margin-bottom: 1rem;
  max-width: 100%;
  display: block;
}
.memory-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #fff;
  margin-bottom: 0.5rem;
}
.memory-desc {
  color: #9ca3af;
}
.memory-footer {
  margin-top: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.memory-date {
  color: #ec4899;
}
.memory-heart {
  color: #ef4444;
  font-size: 1.25rem;
  transition: transform 0.2s;
  cursor: pointer;
}
.memory-heart:hover {
  transform: scale(1.25);
}
.wave-container {
  height: 8rem;
  position: relative;
  overflow: hidden;
  background: linear-gradient(180deg, transparent, rgba(255,192,203,0.1));
}
.wave {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 200%;
  height: 100px;
  background: url('data:image/svg+xml,<svg viewBox="0 0 1200 120" xmlns="http://www.w3.org/2000/svg"><path d="M0,0V46.29c47.79,22.2,103.59,32.17,158,28,70.36-5.37,136.33-33.31,206.8-37.5C438.64,32.43,512.34,53.67,583,72.05c69.27,18,138.3,24.88,209.4,13.08,36.15-6,69.85-17.84,104.45-29.34C989.49,25,1113-14.29,1200,52.47V0Z" fill="%23ff69b450" /></svg>') repeat-x;
  background-size: 1200px 100px;
  animation: wave 12s linear infinite;
  opacity: 0.3;
}
.wave2 { animation-delay: -2s; }
.wave3 { animation-delay: -4s; }

/* 保留原有动画和自定义样式 */
@keyframes glow {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.8; }
}
.animate-glow {
  animation: glow 4s ease-in-out infinite;
}
.animate-glow-delayed {
  animation: glow 4s ease-in-out infinite;
  animation-delay: 2s;
}
@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 0.5; }
  50% { transform: scale(1.05); opacity: 0.8; }
}
.animate-pulse {
  animation: pulse 4s ease-in-out infinite;
}
@property --rotate {
  syntax: "<angle>";
  initial-value: 0deg;
  inherits: false;
}
.memory-card::before {
  content: "";
  position: absolute;
  inset: -1px;
  border-radius: inherit;
  padding: 1px;
  background: linear-gradient(var(--rotate), #ff69b4, #9370db, #ff69b4);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  animation: rotate 3s linear infinite;
}
@keyframes rotate {
  0% { --rotate: 0deg; }
  100% { --rotate: 360deg; }
}
@keyframes cardFloat {
  0%, 100% { transform: translateY(0) rotateX(0); }
  50% { transform: translateY(-20px) rotateX(3deg); }
}
.neon-text {
  text-shadow: 0 0 10px rgba(255, 182, 193, 0.8),
    0 0 20px rgba(255, 105, 180, 0.8),
    0 0 30px rgba(255, 20, 147, 0.8);
}
@keyframes wave {
  0% { transform: translateX(0); }
  100% { transform: translateX(-600px); }
}

/* 相恋时间展示样式 */
.love-timer-section {
  position: relative;
  z-index: 10;
  padding: 4rem 1.5rem 2rem;
  display: flex;
  justify-content: center;
  align-items: center;
}

.love-timer-card {
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(12px);
  border-radius: 2rem;
  padding: 3rem 2rem;
  border: 1px solid rgba(255,255,255,0.2);
  box-shadow: 0 8px 40px rgba(0,0,0,0.2), 0 0 30px rgba(255,182,193,0.4), 0 0 60px rgba(255,105,180,0.3);
  text-align: center;
  max-width: 600px;
  width: 100%;
  animation: fadeIn 0.8s ease-in;
}

.avatars-container {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
  position: relative;
}

.avatar {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  object-fit: cover;
  border: 4px solid rgba(255,255,255,0.3);
  box-shadow: 0 8px 30px rgba(236, 72, 153, 0.4), 0 0 20px rgba(168, 85, 247, 0.3);
  transition: transform 0.3s, box-shadow 0.3s;
  animation: avatarFloat 3s ease-in-out infinite;
  max-width: 100%;
  display: block;
}

.avatar-left {
  animation-delay: 0s;
}

.avatar-right {
  animation-delay: 0.5s;
}

.avatar:hover {
  transform: scale(1.1);
  box-shadow: 0 12px 40px rgba(236, 72, 153, 0.6), 0 0 30px rgba(168, 85, 247, 0.5);
}

.heart-between {
  position: relative;
  z-index: 5;
}

.heart-icon {
  font-size: 3rem;
  display: inline-block;
  animation: heartBeat 1.5s ease-in-out infinite;
  filter: drop-shadow(0 0 10px rgba(255, 105, 180, 0.8));
}

.love-timer-info {
  margin-top: 1.5rem;
}

.love-timer-label {
  color: #d1d5db;
  font-size: 1.125rem;
  margin-bottom: 1rem;
}

.love-timer-display {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
  flex-wrap: wrap;
}

.timer-number {
  font-size: 2.5rem;
  font-weight: bold;
  background: linear-gradient(to right, #ec4899, #a855f7);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  color: transparent;
  text-shadow: 0 0 20px rgba(236, 72, 153, 0.5);
  animation: numberGlow 2s ease-in-out infinite;
}

.timer-unit {
  font-size: 1.25rem;
  color: #ec4899;
  font-weight: 600;
  margin: 0 0.25rem;
}

.love-timer-days {
  color: #a855f7;
  font-size: 1rem;
  margin-top: 0.5rem;
  opacity: 0.8;
}

@keyframes avatarFloat {
  0%, 100% { 
    transform: translateY(0) rotate(0deg);
  }
  50% { 
    transform: translateY(-10px) rotate(2deg);
  }
}

@keyframes heartBeat {
  0%, 100% { 
    transform: scale(1);
  }
  25% { 
    transform: scale(1.2);
  }
  50% { 
    transform: scale(1);
  }
  75% { 
    transform: scale(1.15);
  }
}

@keyframes numberGlow {
  0%, 100% { 
    opacity: 1;
    filter: brightness(1);
  }
  50% { 
    opacity: 0.9;
    filter: brightness(1.2);
  }
}

/* 页面内容通用样式 */
.page-content {
  position: relative;
  z-index: 10;
  padding-top: 6rem;
  min-height: calc(100vh - 6rem);
}

.page-header {
  text-align: center;
  padding: 3rem 1.5rem 2rem;
}

.page-title {
  font-size: 3rem;
  font-weight: bold;
  background: linear-gradient(to right, #ec4899, #a855f7);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  color: transparent;
  margin-bottom: 1rem;
}

.page-subtitle {
  color: #d1d5db;
  font-size: 1.125rem;
}

/* 相册页面样式 */
.album-controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
  padding: 1.5rem;
  flex-wrap: wrap;
}

.album-btn {
  padding: 0.75rem 1.5rem;
  background: linear-gradient(to right, #ec4899, #a855f7);
  color: #fff;
  border: none;
  border-radius: 9999px;
  font-size: 1rem;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.2s;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.album-btn:hover {
  opacity: 0.9;
  transform: scale(1.05);
}

.album-btn span {
  font-size: 1.25rem;
}

.add-photo-form-card {
  max-width: 600px;
  margin: 0 auto 2rem;
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(6px);
  border-radius: 1rem;
  padding: 2rem;
  border: 1px solid rgba(255,255,255,0.1);
  box-shadow: 0 4px 30px rgba(0,0,0,0.1), 0 0 20px rgba(255,182,193,0.3);
  animation: fadeIn 0.5s ease-in;
}

.photo-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.category-gallery {
  max-width: 1400px;
  margin: 0 auto 2rem;
  padding: 0 1.5rem;
}

.category-list {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  justify-content: center;
}

.category-btn {
  padding: 0.5rem 1.5rem;
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(6px);
  color: #fff;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 9999px;
  font-size: 0.875rem;
  cursor: pointer;
  transition: all 0.3s;
}

.category-btn:hover {
  background: rgba(236, 72, 153, 0.2);
  border-color: rgba(236, 72, 153, 0.5);
  transform: translateY(-2px);
}

.category-btn-active {
  background: linear-gradient(to right, #ec4899, #a855f7);
  border-color: transparent;
  color: #fff;
}

.album-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
  padding: 2rem 1.5rem;
  max-width: 1400px;
  margin: 0 auto;
}

.album-item {
  position: relative;
  border-radius: 1rem;
  overflow: hidden;
  cursor: pointer;
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(255,255,255,0.1);
  box-shadow: 0 4px 30px rgba(0,0,0,0.1), 0 0 20px rgba(255,182,193,0.3);
  transition: transform 0.3s;
  aspect-ratio: 1;
}

.album-item:hover {
  transform: scale(1.05) translateY(-5px);
  box-shadow: 0 8px 40px rgba(0,0,0,0.2), 0 0 30px rgba(255,182,193,0.5);
}

.album-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
  max-width: 100%;
  display: block;
}

.album-item:hover .album-img {
  transform: scale(1.1);
}

.album-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
  padding: 1.5rem 1rem 1rem;
  transform: translateY(100%);
  transition: transform 0.3s;
}

.album-item:hover .album-overlay {
  transform: translateY(0);
}

.album-item-title {
  color: #fff;
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.album-item-date {
  color: #ec4899;
  font-size: 0.875rem;
  margin-bottom: 0.5rem;
}

.album-item-category {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  background: rgba(168, 85, 247, 0.2);
  border: 1px solid rgba(168, 85, 247, 0.4);
  border-radius: 9999px;
  color: #c084fc;
  font-size: 0.75rem;
}

/* 日记页面样式 */
.diary-controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
  padding: 1.5rem;
  flex-wrap: wrap;
}

.diary-btn {
  padding: 0.75rem 1.5rem;
  background: linear-gradient(to right, #ec4899, #a855f7);
  color: #fff;
  border: none;
  border-radius: 9999px;
  font-size: 1rem;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.2s;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.diary-btn:hover {
  opacity: 0.9;
  transform: scale(1.05);
}

.add-diary-form-card {
  max-width: 800px;
  margin: 0 auto 2rem;
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(6px);
  border-radius: 1rem;
  padding: 2rem;
  border: 1px solid rgba(255,255,255,0.1);
  box-shadow: 0 4px 30px rgba(0,0,0,0.1), 0 0 20px rgba(255,182,193,0.3);
  animation: fadeIn 0.5s ease-in;
}

.diary-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-select {
  cursor: pointer;
}

.form-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
}

.form-cancel-btn {
  padding: 0.75rem 2em;
  background: rgba(255,255,255,0.1);
  color: #fff;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 9999px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.2s;
  font-weight: 600;
}

.form-cancel-btn:hover {
  background: rgba(255,255,255,0.2);
  transform: scale(1.05);
}

.diary-list {
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.diary-card {
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(6px);
  border-radius: 1rem;
  padding: 2rem;
  border: 1px solid rgba(255,255,255,0.1);
  box-shadow: 0 4px 30px rgba(0,0,0,0.1), 0 0 20px rgba(255,182,193,0.3);
  transition: transform 0.3s, box-shadow 0.3s;
}

.diary-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 40px rgba(0,0,0,0.2), 0 0 30px rgba(255,182,193,0.5);
}

.diary-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(255,255,255,0.1);
}

.diary-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #fff;
}

.diary-date {
  color: #ec4899;
  font-size: 0.875rem;
}

.diary-content {
  color: #d1d5db;
  line-height: 1.8;
  font-size: 1rem;
  margin-bottom: 1rem;
}

.diary-footer {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}

.diary-mood,
.diary-weather {
  color: #a855f7;
  font-size: 0.875rem;
  padding: 0.25rem 0.75rem;
  background: rgba(168, 85, 247, 0.1);
  border-radius: 9999px;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

/* 留言页面样式 */
.message-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 2rem;
}

.message-form-card {
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(6px);
  border-radius: 1rem;
  padding: 2rem;
  border: 1px solid rgba(255,255,255,0.1);
  box-shadow: 0 4px 30px rgba(0,0,0,0.1), 0 0 20px rgba(255,182,193,0.3);
  height: fit-content;
  position: sticky;
  top: 6rem;
}

.form-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #fff;
  margin-bottom: 1.5rem;
  background: linear-gradient(to right, #ec4899, #a855f7);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  color: transparent;
}

.message-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-input,
.form-textarea {
  background: rgba(0,0,0,0.3);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 0.5rem;
  padding: 0.75rem 1rem;
  color: #fff;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: #ec4899;
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: #9ca3af;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  font-family: inherit;
}

.form-submit-btn {
  padding: 0.75rem 2em;
  background: linear-gradient(to right, #ec4899, #a855f7);
  color: #fff;
  border: none;
  border-radius: 9999px;
  font-size: 1rem;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.2s;
  font-weight: 600;
}

.form-submit-btn:hover {
  opacity: 0.9;
  transform: scale(1.05);
}

.message-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.message-card {
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(6px);
  border-radius: 1rem;
  padding: 1.5rem;
  border: 1px solid rgba(255,255,255,0.1);
  box-shadow: 0 4px 30px rgba(0,0,0,0.1), 0 0 20px rgba(255,182,193,0.3);
  transition: transform 0.3s, box-shadow 0.3s;
  animation: fadeIn 0.5s ease-in;
}

.message-card:hover {
  transform: translateX(5px);
  box-shadow: 0 8px 40px rgba(0,0,0,0.2), 0 0 30px rgba(255,182,193,0.5);
}

.message-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid rgba(255,255,255,0.1);
}

.message-name {
  color: #ec4899;
  font-weight: 600;
  font-size: 1.125rem;
}

.message-time {
  color: #9ca3af;
  font-size: 0.875rem;
}

.message-text {
  color: #d1d5db;
  line-height: 1.8;
  font-size: 1rem;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 响应式设计 */
@media (max-width: 768px) {
  .navbar-inner {
    padding: 0 1rem;
    height: 3.5rem;
  }
  
  .navbar-title {
    font-size: 1.5rem;
  }
  
  .navbar-menu {
    gap: 0.5rem;
  }
  
  .nav-btn {
    font-size: 0.875rem;
    padding: 0.4em 1em;
  }
  
  .message-container {
    grid-template-columns: 1fr;
    padding: 1rem;
    gap: 1.5rem;
  }
  
  .message-form-card {
    position: static;
    padding: 1.5rem;
  }
  
  .album-grid {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    gap: 1rem;
    padding: 1rem;
  }
  
  .page-title {
    font-size: 2rem;
  }
  
  .page-subtitle {
    font-size: 1rem;
  }
  
  .page-header {
    padding: 2rem 1rem 1.5rem;
  }
  
  .hero-section {
    padding-top: 6rem;
    padding-bottom: 3rem;
    padding-left: 1rem;
    padding-right: 1rem;
  }
  
  .hero-inner {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .hero-title {
    font-size: 2rem;
  }
  
  .hero-desc {
    font-size: 1rem;
  }
  
  .hero-img {
    width: 100%;
    max-width: 100%;
  }
  
  .memory-cards {
    grid-template-columns: 1fr;
    padding: 3rem 1rem;
    gap: 1.5rem;
  }
  
  .memory-card {
    padding: 1rem;
  }
  
  .memory-img {
    height: 10rem;
  }
  
  .memory-title {
    font-size: 1.125rem;
  }
  
  .memory-desc {
    font-size: 0.875rem;
  }
  
  .love-timer-section {
    padding: 3rem 1rem 1.5rem;
  }
  
  .love-timer-card {
    padding: 2rem 1.5rem;
    border-radius: 1.5rem;
  }
  
  .avatar {
    width: 80px;
    height: 80px;
    border-width: 3px;
  }
  
  .heart-icon {
    font-size: 2rem;
  }
  
  .avatars-container {
    gap: 1rem;
    margin-bottom: 1.5rem;
  }
  
  .timer-number {
    font-size: 2rem;
  }
  
  .timer-unit {
    font-size: 1rem;
  }
  
  .love-timer-label {
    font-size: 1rem;
  }
  
  .love-timer-days {
    font-size: 0.875rem;
  }
  
  .love-timer-display {
    gap: 0.25rem;
  }
  
  .album-controls {
    padding: 1rem;
    gap: 0.75rem;
  }
  
  .album-btn {
    padding: 0.625rem 1.25rem;
    font-size: 0.875rem;
  }
  
  .add-photo-form-card,
  .add-diary-form-card {
    margin: 0 1rem 1.5rem;
    padding: 1.5rem;
  }
  
  .category-gallery {
    padding: 0 1rem;
  }
  
  .category-list {
    gap: 0.5rem;
  }
  
  .category-btn {
    padding: 0.4rem 1rem;
    font-size: 0.75rem;
  }
  
  .diary-controls {
    padding: 1rem;
  }
  
  .diary-btn {
    padding: 0.625rem 1.25rem;
    font-size: 0.875rem;
  }
  
  .diary-list {
    padding: 1rem;
    gap: 1.5rem;
  }
  
  .diary-card {
    padding: 1.5rem;
  }
  
  .diary-title {
    font-size: 1.25rem;
  }
  
  .diary-content {
    font-size: 0.875rem;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .form-actions {
    flex-direction: column;
  }
  
  .form-submit-btn,
  .form-cancel-btn {
    width: 100%;
  }
}

@media (max-width: 480px) {
  .navbar-title {
    font-size: 1.25rem;
  }
  
  .navbar-menu {
    gap: 0.25rem;
  }
  
  .nav-btn {
    font-size: 0.75rem;
    padding: 0.35em 0.75em;
  }
  
  .hero-title {
    font-size: 1.75rem;
  }
  
  .page-title {
    font-size: 1.75rem;
  }
  
  .album-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
  
  .avatar {
    width: 70px;
    height: 70px;
  }
  
  .heart-icon {
    font-size: 1.75rem;
  }
  
  .timer-number {
    font-size: 1.75rem;
  }
  
  .memory-cards {
    padding: 2rem 0.75rem;
  }
  
  .love-timer-card {
    padding: 1.5rem 1rem;
  }
}
</style>