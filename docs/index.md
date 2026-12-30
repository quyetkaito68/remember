---
title: "REMEMBER — Personal Knowledge Base"
description: "Bảng mục lục toàn bộ kiến thức"
---

# MỤC LỤC
---

## 00 Life

- **Tips**
  - [Cach Gap Quan Ao](/00-life/tips/cach-gap-quan-ao)
  - [Cach That Nut](/00-life/tips/cach-that-nut)
- **Y HọC**
  - [Dot Quy](/00-life/y-học/dot-quy)

---

## About

- [About](/about) -- Kiến trúc tổng thể và luồng hoạt động của website REMEMBER

---

## 🤖 AI

- [AI Coding Ecosystem](/AI/AI-coding-eco-system-overview) -- Tổng quan hệ sinh thái AI Coding từ Model, Runtime, API, Coding Agent đến IDE.
- [AI Friendly Technology](/AI/AI-friendly) -- "Hướng dẫn chọn công nghệ và kiến trúc phù hợp cho sản phẩm AI-friendly"
- **Agent**
  - [Claude Code Free](/AI/agent/claude-code-free) -- Hướng dẫn cấu hình Claude Code sử dụng model AI miễn phí thông qua OpenRouter thay vì dùng API key chính thức của Anthropic.
  - [AI Agent Coding](/AI/agent/list-agent-code) -- Danh sách các AI Coding Agent phổ biến, sắp xếp theo thời gian ra mắt, kèm rating, giá và tính năng chính.
  - [OpenCode](/AI/agent/opencode) -- OpenCode là AI coding agent mã nguồn mở chạy trong terminal, hỗ trợ đa model (Claude, GPT, Gemini,...) cho lập trình viên.
  - [Tối ưu Token](/AI/agent/token-optimization) -- Hướng dẫn agent-agnostic về tiết kiệm token, quản lý context window và kỹ thuật prompting cho mọi AI coding agent (opencode, Claude Code, Cline, Continue...).
  - [Token](/AI/agent/token-claude-code) -- Các kỹ thuật tiết kiệm token đặc thù cho Claude Code CLI — slash commands, CLAUDE.md, Plan Mode, Sub-agents.

---

## 💻 Computer

- **File**
  - [Markdown](/computer/file/markdown) -- Tổng hợp cú pháp Markdown - text formatting, lists, code blocks, tables, images, links, task lists, và extended syntax.
  - [Mermaid](/computer/file/mermaid) -- Hướng dẫn sử dụng Mermaid - Flowchart, Sequence, Class, Gantt, Pie — render diagram trực tiếp từ Markdown.
- **Linux**
  - [Vim](/computer/linux/vim-command) -- 'Các thao tác Vim cơ bản nhất: mở file, edit, save, delete, select, exit, và các mode.'
  - [Nano](/computer/linux/nano-command) -- 'Các thao tác Nano cơ bản nhất: mở file, edit, save, search, cut, exit.'
- **Network Internet**
  - [Network & Internet Cơ Bản](/computer/network-internet/network-internet-co-ban) -- Kiến thức cơ bản về mạng máy tính và internet, bao gồm ISP, DNS, địa chỉ IP và các giao thức mạng.
- **System Admin**
  - [PAM](/computer/system-admin/pam) -- 'Kiến trúc, luồng hoạt động và các giải pháp PAM dùng trong doanh nghiệp để quản lý truy cập remote vào hệ thống máy chủ'
  - [Vdi](/computer/system-admin/vdi)
- **Windows**
  - [Mklink](/computer/windows/mklink) -- 'Cách tạo symbolic link (symlink) trên Windows bằng lệnh mklink — trỏ folder/file ảo đến vị trí thật'
  - [Tạo Task Windows](/computer/windows/create-task) -- 'Hướng dẫn tạo task chạy định kỳ bằng Task Scheduler — ví dụ với script clean-temp.bat dọn dẹp temp hàng ngày'
  - [RAM trên Windows](/computer/windows/RAM) -- 'Hiểu toàn diện về RAM trên Windows: physical memory, virtual memory, commit, pagefile, working set, cache, memory leak, cách đọc Task Manager và các công cụ chẩn đoán.'
  - [Windows Startup App](/computer/windows/startup-app) -- 'Các cơ chế khởi động ứng dụng cùng Windows — Startup folder, Registry Run, Task Scheduler, Autoruns'
  - [User, Group & Permission Trên Windows](/computer/windows/user-user-role-permission) -- 'Mô hình quản lý user, group, permission trên Windows và cách phân quyền thực tế cho một máy tính dùng chung trong gia đình.'
  - [Dọn dẹp AppData trên Windows](/computer/windows/don-dep-appdata-windows) -- Hướng dẫn dọn dẹp thư mục AppData trên Windows an toàn, bao gồm cache ứng dụng, file tạm và dữ liệu còn sót lại sau khi uninstall.
  - [Excel Googlesheets](/computer/windows/excel-googlesheets)

---

## 🗄️ Database

- **Mysql**
  - [Collation & Character Set trong MySQL](/database/mysql/collation-charset) -- Tổng quan về character set và collation trong MySQL, cách kiểm tra và xử lý lỗi khi so sánh.
  - [Get database size](/database/mysql/get-size-database) -- Truy vấn lấy kích thước dữ liệu, index và tổng dung lượng của từng bảng trong database MySQL.
  - [Kiểm tra Collation MySQL](/database/mysql/kiem-tra-collation) -- Hướng dẫn xác định các bảng và cột trong MySQL không dùng collation utf8mb4_0900_as_ci.
  - [Illegal mix of collations](/database/mysql/xu-ly-collation-mix) -- Nguyên nhân, chẩn đoán và cách xử lý khi gặp tình trạng mix collation (connection/session, biến user-defined, TEXT vs VARCHAR).
  - [MySQL trả GUID dạng VARCHAR](/database/mysql/stored-procedure-char-guid) -- Ghi lại lỗi C# parse GUID khi stored procedure trả biến CHAR(36) dưới dạng VARCHAR(36).
  - [Backup MySQL Database với mysqldump](/database/mysql/0-backup/dump-database) -- Script dump database MySQL tự động backup cấu trúc, procedures và triggers.
  - [Restore MySQL Database](/database/mysql/1-restore/restore-database) -- Khôi phục database MySQL từ file dump .sql bằng command mysql.
  - [Lỗi retrieval of the rsa public key is not enabled for insecure connections](/database/mysql/loi-retrieval-of-the-rsa-public-key-is-not-enabled-for-insecure-connections) -- Nguyên nhân và cách khắc phục lỗi RSA public key trong MySQL khi kết nối không an toàn.

---

## 🛠️ Developer

- **1 Front End**
  - [1.FrontEnd](/developer/1-front-end/) -- "Ghi chú về các công cụ và kiến thức frontend"
  - [NPM Dependencies](/developer/1-front-end/dependencies) -- "Phân biệt dependencies, devDependencies, peerDependencies và chẩn đoán lỗi cài đặt, resolve thư viện bằng npm"
  - [NPM Version Ranges](/developer/1-front-end/dependencies-version) -- "Cách đọc Semantic Versioning, hiểu version range trong package.json và kiểm soát phiên bản npm thực sự cài"
- **3 Caching**
  - [3.Caching](/developer/3-caching/) -- "Mục lục kiến thức về cache trên frontend, CDN và backend"
  - [Tổng Quan Cache](/developer/3-caching/cache-overview) -- "Tổng quan cache trên browser, CDN và backend; cách chọn nơi lưu, chiến lược cập nhật và lỗi thường gặp"
  - [localStorage Cache](/developer/3-caching/localstorage-cache) -- "Cơ chế lưu trữ, vị trí dữ liệu, giới hạn, bảo mật và cách dùng localStorage làm cache an toàn"
  - [sessionStorage Cache](/developer/3-caching/sessionstorage-cache) -- "Phạm vi theo tab, vòng đời và cách dùng sessionStorage cho trạng thái tạm phía browser"
  - [IndexedDB Cache](/developer/3-caching/indexeddb-cache) -- "Lưu cache phía browser với IndexedDB: transaction, quota, version schema và xử lý lỗi"
  - [Browser HTTP Cache](/developer/3-caching/browser-http-cache) -- "Cách browser cache HTTP response trên memory hoặc disk qua Cache-Control, validator và cache key"
  - [CDN Cache](/developer/3-caching/cdn-cache) -- "Cache ở CDN/Cloudflare: cache key, TTL, purge, cache riêng tư và cách debug"
  - [Backend Memory Cache](/developer/3-caching/backend-memory-cache) -- "Cache trong RAM của process backend: latency, giới hạn instance, eviction và cache stampede"
  - [Redis Cache](/developer/3-caching/redis-cache) -- "Dùng Redis làm distributed cache: key, TTL, invalidation, eviction và vận hành khi Redis lỗi"
- **Authentication**
  - [Authentication](/developer/authentication/) -- "Bản chất, luồng xác thực danh tính và cách chọn session, token, OAuth/OIDC"
- **Authorization**
  - [Authorization](/developer/authorization/) -- "Bản chất phân quyền, mô hình kiểm soát truy cập và checklist thực thi"
- **Browser Extensions**
  - [Tổng Quan Browser Extension](/developer/browser-extensions/browser-extension-overview) -- Giới thiệu toàn diện về browser extension — kiến trúc, khả năng, hạn chế, framework và stack phát triển năm 2026
  - [Hướng Dẫn Phát Triển & Publish Browser Extension](/developer/browser-extensions/browser-extension-dev-guide) -- Cách cấu trúc project, test tại local, và publish extension lên Chrome Web Store, Firefox Add-ons, Edge Add-ons
- **Browsers And Chrome Devtools**
  - [00 Overview](/developer/browsers-and-chrome-devtools/00-overview)
  - [01 Browser Architecture](/developer/browsers-and-chrome-devtools/01-browser-architecture)
  - [02 Rendering Engine](/developer/browsers-and-chrome-devtools/02-rendering-engine)
  - [03 Javascript Engine](/developer/browsers-and-chrome-devtools/03-javascript-engine)
  - [04 Rendering Pipeline](/developer/browsers-and-chrome-devtools/04-rendering-pipeline)
  - [05 Dom Cssom](/developer/browsers-and-chrome-devtools/05-dom-cssom)
  - [06 Layout Paint Composite](/developer/browsers-and-chrome-devtools/06-layout-paint-composite)
  - [07 Event Loop](/developer/browsers-and-chrome-devtools/07-event-loop)
  - [08 Web Apis](/developer/browsers-and-chrome-devtools/08-web-apis)
  - [09 Networking](/developer/browsers-and-chrome-devtools/09-networking)
  - [10 Http Lifecycle](/developer/browsers-and-chrome-devtools/10-http-lifecycle)
  - [11 Http2 Http3](/developer/browsers-and-chrome-devtools/11-http2-http3)
  - [12 Browser Cache](/developer/browsers-and-chrome-devtools/12-browser-cache)
  - [13 Web Storage](/developer/browsers-and-chrome-devtools/13-web-storage)
  - [14 Service Worker Pwa](/developer/browsers-and-chrome-devtools/14-service-worker-pwa)
  - [15 Websocket Sse](/developer/browsers-and-chrome-devtools/15-websocket-sse)
  - [16 Webassembly](/developer/browsers-and-chrome-devtools/16-webassembly)
  - [17 Browser Security](/developer/browsers-and-chrome-devtools/17-browser-security)
  - [18 Xss Csrf](/developer/browsers-and-chrome-devtools/18-xss-csrf)
  - [19 Chrome Devtools](/developer/browsers-and-chrome-devtools/19-chrome-devtools)
  - [20 Devtools Elements](/developer/browsers-and-chrome-devtools/20-devtools-elements)
  - [21 Devtools Network](/developer/browsers-and-chrome-devtools/21-devtools-network)
  - [22 Devtools Sources](/developer/browsers-and-chrome-devtools/22-devtools-sources)
  - [23 Devtools Performance](/developer/browsers-and-chrome-devtools/23-devtools-performance)
  - [24 Devtools Memory](/developer/browsers-and-chrome-devtools/24-devtools-memory)
  - [25 Devtools Application](/developer/browsers-and-chrome-devtools/25-devtools-application)
  - [26 Lighthouse](/developer/browsers-and-chrome-devtools/26-lighthouse)
  - [27 Cdp](/developer/browsers-and-chrome-devtools/27-cdp)
  - [28 Puppeteer Playwright](/developer/browsers-and-chrome-devtools/28-puppeteer-playwright)
  - [29 Browser Automation](/developer/browsers-and-chrome-devtools/29-browser-automation)
  - [30 Reverse Engineering](/developer/browsers-and-chrome-devtools/30-reverse-engineering)
  - [31 Web Scraping](/developer/browsers-and-chrome-devtools/31-web-scraping)
  - [32 Anti Bot](/developer/browsers-and-chrome-devtools/32-anti-bot)
  - [33 Performance Optimization](/developer/browsers-and-chrome-devtools/33-performance-optimization)
  - [34 Debugging Guide](/developer/browsers-and-chrome-devtools/34-debugging-guide)
  - [35 Case Studies](/developer/browsers-and-chrome-devtools/35-case-studies)
- **Dev Skills**
  - [Polling API từ Console](/developer/dev-skills/fetch-api) -- Cách gọi fetch liên tục từ Chrome DevTools Console để kiểm tra health endpoint
- **Jmetter**
  - [JMeter — Chạy Test Plan Với jmeter-run.bat](/developer/jmetter/jmeter-run) -- 'Sử dụng file jmeter-run.bat để chạy JMeter non-GUI với test plan có sẵn, tự động sinh HTML report'
  - [JMeter — Tạo Test Plan Cơ Bản](/developer/jmetter/jmeter-plan) -- 'Hướng dẫn tạo test plan JMeter từ A-Z: record request, xử lý dữ liệu, trích xuất kết quả và sinh data'
  - [Performance Test — Kiến thức nền tảng & Các loại kiểm thử](/developer/jmetter/performance-test-beginner) -- 'Tổng hợp khái niệm CCU, Tenant, User, Request; công thức tính toán; mối liên hệ CCU-Thread trong JMeter; các kiểu kiểm thử performance và những điểm quan trọng thường bị bỏ sót'
  - [Bài toán Performance Test — AMIS Kiểm toán SaaS](/developer/jmetter/performance-test-example) -- 'Bài toán thực tế: xác định quy mô user/tenant, tính CCU, thiết kế kịch bản kiểm thử hiệu năng cho phần mềm kiểm toán SaaS với bzm - Concurrency Thread Group, cấu hình JMeter và thời gian chạy cụ thể'
- **Misa Document**
  - [Tối Ưu Hiệu Năng Frontend](/developer/misa-document/performance-front-end) -- Checklist tối ưu tải trang, Vue, JavaScript và request API.
  - [Tối Ưu Hiệu Năng Backend](/developer/misa-document/performance-backend) -- Ghi chú tối ưu xử lý, truy vấn, truyền tải dữ liệu và tác vụ nền.
  - [Hiệu Năng Database](/developer/misa-document/database-performance-tips) -- Ghi chú thiết kế index, đọc execution plan và tối ưu truy vấn MySQL.
- **Nodejs And Npm**
  - [Node.js, npm và quản lý version](/developer/nodejs-and-npm/nodejs-and-npm) -- Cài đặt Node.js, npm, quản lý nhiều version với nvm/Volta/fnm, và xử lý lỗi thường gặp
- **Performance**
  - [Performance Backend C Sharp](/developer/performance/performance-backend-c-sharp)
  - [Performance Front End](/developer/performance/performance-front-end)
- **Tool**
  - [Developer Tools](/developer/tool/dev-tool-list) -- 'Danh sách công cụ developer — dạng bảng tối giản.'

---

## 🔀 DevOps

- **Builder**
  - [Build C# Backend Solution — 3 Lệnh Dotnet Cốt Lõi](/devops/builder/build-dotnet-command) -- 'Ba lệnh dotnet clean, restore, build dùng để build project/solution C# backend trong CI/CD hoặc local'
  - [Run ASP.NET Core — Chạy Project Sau Khi Build](/devops/builder/dotnet-run) -- 'Hướng dẫn chạy file .dll của ASP.NET Core bằng CLI, thiết lập môi trường Development/Production'
- **Docker**
  - [Docker Desktop](/devops/docker/docker-desktop-config) -- 'Hướng dẫn cài đặt, cấu hình Docker Desktop để làm việc với registry nội bộ (Harbor) trong mạng local'
- **Jenkins**
  - [Jenkins](/devops/jenkins/jenkins)
- **Kafka**
  - [Apache Kafka — Tổng Quan](/devops/kafka/kafka) -- 'Kafka là gì, mô hình pub-sub, kiến trúc và các công cụ GUI quản lý Kafka'
  - [Apache Kafka — Cài Đặt & Vận Hành Trên Linux](/devops/kafka/kafka-setup) -- Cài đặt, cấu hình, các lệnh CLI cơ bản, xem log và xử lý sự cố Kafka trên Linux
  - [Apache Kafka — Theo Dõi & Xử Lý Lag](/devops/kafka/kafka-lag) -- Cách xem lag, nguyên nhân lag tăng cao và các biện pháp xử lý trong Kafka

---

## 🎮 Game

- [Tổng quan Game Development](/game/00-overview) -- Tổng quan ngành phát triển game từ ý tưởng đến sản phẩm hoàn chỉnh
- [Lịch sử Công nghệ Game](/game/01-history) -- Tiến hóa công nghệ game từ Assembly đến Generative AI
- [Phân loại Game](/game/02-game-types) -- Phân loại game theo đồ họa (2D/3D/VR) và gameplay (FPS/RPG/MOBA)
- [Nền tảng Game](/game/03-platforms) -- Các nền tảng mà game có thể chạy trên - PC, Console, Mobile, Browser, Cloud, VR/AR
- [Game Engine](/game/04-game-engines) -- Cấu trúc game engine và các chuẩn chung
- [Graphics API](/game/05-graphics-api) -- Lớp giao tiếp trực tiếp giữa Game/Engine và GPU - OpenGL, Vulkan, DirectX, Metal
- [Game Loop](/game/07-game-loop) -- Chu trình lặp Input → Update → Render - "trái tim" của mọi game
- [Kiến trúc Game](/game/17-architecture) -- ECS, Component Based, Actor Model - các kiến trúc phổ biến trong game dev
- [Lộ trình học Game Development](/game/roadmap) -- Từ cơ bản đến AAA Architecture

---

## 🌿 Git

- [Git Commands — Các lệnh Git hay dùng nhất](/git/git-command) -- 'Danh sách các lệnh Git thông dụng nhất: branch, commit, reset, restore, conflict, credential — kèm giải thích ngắn gọn.'
- [Git nâng cao](/git/git-advanced) -- 'Ghi chú về cách Git lưu dữ liệu trong .git, hiệu năng trên Windows và cách chỉ xem thay đổi trong thư mục hiện tại.'
- [Hướng dẫn sử dụng Git](/git/git-guide) -- Hướng dẫn cơ bản về Git, từ khởi tạo repository, cấu hình người dùng đến đẩy mã nguồn lên GitHub.
- [Triển khai ứng dụng React + Vite lên GitHub Pages](/git/github-page) -- Hướng dẫn triển khai ứng dụng React TypeScript với Vite lên GitHub Pages sử dụng GitHub Actions CI/CD.

---

## 📂 Organization File

- [Organization File Tool](/organization-file/README) -- Công cụ tự động phân loại và di chuyển file theo loại vào các thư mục đích trên Windows.

---

## 📐 Software Engineering

- [Bản Đồ Thế Giới Phần Mềm](/software/software-overview) -- Tổng quan toàn cảnh thế giới phần mềm — từ nhu cầu người dùng đến cách phần mềm đến tay người dùng.
- [Các Loại Phần Mềm](/software/software-types) -- Hệ thống phân loại phần mềm — System, Application, Embedded, và mối quan hệ giữa chúng.
- [Kiến Trúc Phần Mềm](/software/software-architecture) -- Cách một phần mềm được tổ chức bên trong — từ mô hình-layered đến microservices.
- [Chu Kỳ Sống Phần Mềm](/software/software-lifecycle) -- Phần mềm đi qua các giai đoạn — từ ý tưởng đến bảo trì, retirement. Quy trình SDLC và DevOps.

---

## ⚡ Utilities Script

- [Clean Temp Windows](/utilities-script/clean-temp) -- Hướng dẫn cách clear temp với 1 click giải phóng disk windows
