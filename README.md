# Portfolio Website - Đặng Trung Hiếu

Portfolio website cá nhân hiện đại, responsive và đầy đủ tính năng.

## 🎨 Tính năng

- ✅ Thiết kế hiện đại và responsive
- ✅ Hiệu ứng typing cho tiêu đề
- ✅ Animations mượt mà khi scroll
- ✅ Timeline kinh nghiệm làm việc
- ✅ Skill bars với animation
- ✅ Portfolio projects với hover effects
- ✅ Form liên hệ
- ✅ Mobile menu hamburger
- ✅ Nút scroll to top
- ✅ Navigation active khi scroll
- ✅ Social media links
- ✅ Download CV button

## 📁 Cấu trúc File

```
pofolio/
├── index.html              # File HTML chính
├── style.css              # File CSS styling
├── script.js              # File JavaScript
├── README.md              # File hướng dẫn này
└── DANG-TRUNG-HIEU-TopCV.vn-240226.202342.pdf  # File CV
```

## 🚀 Cách sử dụng

1. **Mở file**: Mở `index.html` bằng trình duyệt web
2. **Tùy chỉnh thông tin**: 
   - Mở `index.html` và thay đổi nội dung theo thông tin của bạn
   - Cập nhật ảnh profile, thông tin liên hệ, skills, kinh nghiệm, dự án

## ✏️ Tùy chỉnh nội dung

### 1. Thông tin cá nhân (Hero Section)

Tìm và sửa trong file `index.html`:

```html
<h1 class="hero-title">
    Xin chào, tôi là <br>
    <span class="gradient-text">Tên của bạn</span>
</h1>
```

### 2. Ảnh đại diện

Thay thế placeholder images:
- Hero image: `https://via.placeholder.com/400`
- About image: `https://via.placeholder.com/500`

Bạn có thể:
- Upload ảnh vào thư mục và đổi đường dẫn
- Sử dụng link ảnh online

### 3. Thông tin liên hệ

Cập nhật trong section "Về tôi" và "Liên hệ":

```html
<span>email@example.com</span>
<span>+84 XXX XXX XXX</span>
<span>Địa chỉ của bạn</span>
```

### 4. Social Media Links

Thêm link social media của bạn:

```html
<a href="https://linkedin.com/in/username" target="_blank">
    <i class="fab fa-linkedin"></i>
</a>
```

### 5. Kỹ năng (Skills)

Điều chỉnh skill bars:

```html
<div class="skill-item">
    <div class="skill-info">
        <span>Tên Skill</span>
        <span>90%</span>  <!-- Thay đổi % -->
    </div>
    <div class="skill-bar">
        <div class="skill-progress" style="width: 90%"></div>
    </div>
</div>
```

### 6. Kinh nghiệm làm việc

Thêm/sửa timeline items:

```html
<div class="timeline-item">
    <div class="timeline-dot"></div>
    <div class="timeline-content">
        <div class="timeline-date">2022 - Hiện tại</div>
        <h3>Vị trí công việc</h3>
        <h4>Tên công ty</h4>
        <p>Mô tả công việc...</p>
    </div>
</div>
```

### 7. Dự án

Thêm/sửa project cards:

```html
<div class="project-card">
    <div class="project-image">
        <img src="link-to-image" alt="Project">
        <div class="project-overlay">
            <a href="demo-link"><i class="fas fa-external-link-alt"></i></a>
            <a href="github-link"><i class="fab fa-github"></i></a>
        </div>
    </div>
    <div class="project-info">
        <h3>Tên dự án</h3>
        <p>Mô tả dự án</p>
        <div class="project-tags">
            <span>Tech1</span>
            <span>Tech2</span>
        </div>
    </div>
</div>
```

## 🎨 Tùy chỉnh màu sắc

Trong file `style.css`, bạn có thể thay đổi màu sắc chính:

```css
:root {
    --primary-color: #6366f1;      /* Màu chính */
    --secondary-color: #8b5cf6;    /* Màu phụ */
    --accent-color: #ec4899;       /* Màu nhấn */
}
```

## 📱 Responsive Design

Website tự động điều chỉnh cho:
- 💻 Desktop (>768px)
- 📱 Tablet (768px)
- 📱 Mobile (<480px)

## 🌐 Deploy/Hosting

Bạn có thể host website trên:

1. **GitHub Pages** (Miễn phí)
   - Tạo repository mới
   - Upload tất cả files
   - Bật GitHub Pages trong Settings

2. **Netlify** (Miễn phí)
   - Kéo thả folder vào netlify.com/drop
   - Website tự động deploy

3. **Vercel** (Miễn phí)
   - Import từ GitHub
   - Auto deploy

## 📧 Form liên hệ

Form hiện tại sử dụng `mailto`. Để có form thực sự hoạt động, bạn có thể:

1. **EmailJS** (Miễn phí): https://www.emailjs.com/
2. **Formspree** (Miễn phí): https://formspree.io/
3. **Backend riêng** với Node.js/PHP

## 🔧 Các tính năng tùy chọn

Trong file `script.js` có các tính năng được comment:
- Dark mode toggle
- Custom cursor effect
- Project filter

Bỏ comment để kích hoạt!

## 📝 Checklist cập nhật

- [ ] Đổi tên và thông tin cá nhân
- [ ] Upload ảnh đại diện
- [ ] Cập nhật email, số điện thoại
- [ ] Thêm links social media
- [ ] Cập nhật skills
- [ ] Thêm kinh nghiệm làm việc
- [ ] Thêm dự án đã làm
- [ ] Thêm ảnh dự án
- [ ] Test trên mobile
- [ ] Deploy lên hosting

## 🎯 Tips

1. **Ảnh chất lượng cao**: Sử dụng ảnh có độ phân giải tốt
2. **Tối ưu ảnh**: Nén ảnh trước khi upload (dùng TinyPNG)
3. **Nội dung súc tích**: Viết mô tả ngắn gọn, dễ hiểu
4. **Test trên nhiều thiết bị**: Kiểm tra trên mobile, tablet, desktop
5. **SEO**: Thêm meta tags trong `<head>` để tối ưu SEO

## 🐛 Troubleshooting

**Vấn đề**: Icons không hiển thị
- **Giải pháp**: Kiểm tra kết nối internet (Font Awesome từ CDN)

**Vấn đề**: Animations không hoạt động
- **Giải pháp**: Đảm bảo file script.js được load đúng

**Vấn đề**: Layout bị vỡ trên mobile
- **Giải pháp**: Clear cache và hard reload (Ctrl+Shift+R)

## 📚 Tài nguyên

- Icons: [Font Awesome](https://fontawesome.com/)
- Fonts: [Google Fonts](https://fonts.google.com/)
- Colors: [Coolors](https://coolors.co/)
- Images: [Unsplash](https://unsplash.com/)

## 📞 Support

Nếu có vấn đề, hãy kiểm tra:
1. Console trong Developer Tools (F12)
2. Đảm bảo tất cả files trong cùng folder
3. Kiểm tra đường dẫn files

---

**Chúc bạn có một portfolio tuyệt vời! 🚀**
