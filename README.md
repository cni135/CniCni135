<!doctype html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta
      name="description"
      content="Các liên kết mạng xã hội và kênh liên hệ của CNI."
    />
    <title>CNI | Các liên kết của tôi</title>

    <style>
      * {
        box-sizing: border-box;
      }

      body {
        min-height: 100vh;
        margin: 0;
        padding: 40px 18px;
        font-family: Arial, sans-serif;
        color: #eef2ff;
        background:
          radial-gradient(ellipse at top, #253b70 0%, transparent 55%),
          #101629;
      }

      main {
        width: 100%;
        max-width: 620px;
        margin: 0 auto;
      }

      header {
        margin-bottom: 28px;
        text-align: center;
      }

      h1 {
        margin: 0;
        font-size: clamp(38px, 10vw, 58px);
        letter-spacing: 5px;
      }

      .username {
        margin: 10px 0;
        color: #b8c5e8;
        font-size: 18px;
      }

      .intro {
        max-width: 480px;
        margin: 16px auto 0;
        color: #d2daf0;
        font-size: 16px;
        line-height: 1.6;
      }

      .links {
        display: grid;
        gap: 12px;
      }

      .link {
        display: block;
        padding: 18px 20px;
        color: #fff;
        text-decoration: none;
        background: #1c2946;
        border: 1px solid #34466e;
        border-radius: 14px;
        transition:
          transform 0.2s ease,
          background 0.2s ease,
          border-color 0.2s ease;
      }

      .link:hover,
      .link:focus-visible {
        transform: translateY(-2px);
        background: #26395f;
        border-color: #8aa7ff;
        outline: none;
      }

      .link-title {
        display: block;
        margin-bottom: 6px;
        font-size: 19px;
        font-weight: bold;
      }

      .link-description {
        display: block;
        color: #c1cce6;
        font-size: 14px;
        line-height: 1.5;
      }

      footer {
        margin-top: 26px;
        color: #9eaccb;
        font-size: 13px;
        text-align: center;
      }

      @media (max-width: 480px) {
        body {
          padding: 28px 14px;
        }

        .link {
          padding: 16px;
        }
      }
    </style>
  </head>

  <body>
    <main>
      <header>
        <h1>CNI</h1>
        <p class="username">@cnibloxfruit</p>
        <p class="intro">
          Chào bạn! Đây là nơi tập hợp các kênh của tôi. Hãy chọn một liên kết
          bên dưới để liên hệ, tham gia cộng đồng hoặc liên hệ trực tiếp.
        </p>
      </header>

      <nav class="links" aria-label="Các liên kết của CNI">
        <a
          class="link"
          href="https://www.youtube.com/@Cnimomto"
          target="_blank"
          rel="noopener noreferrer"
        >
          <span class="link-title">YouTube</span>
          <span class="link-description">
            Xem video và theo dõi các nội dung mới của tôi.
          </span>
        </a>
        <a
          class="link"
          href="https://www.facebook.com/share/1AMhU7qKCi/"
          target="_blank"
          rel="noopener noreferrer"
        >
          <span class="link-title">Facebook</span>
          <span class="link-description">
            Truy cập trang Facebook của tôi để xem thông tin và cập nhật.
          </span>
        </a>

        <a
          class="link"
          href="https://zalo.me/0962732430"
          target="_blank"
          rel="noopener noreferrer"
        >
          <span class="link-title">Zalo — Ưu tiên liên hệ</span>
          <span class="link-description">
            Nhắn tin trực tiếp qua Zalo. Đây là kênh liên hệ ưu tiên của tôi.
          </span>
        </a>
      </nav>

      <footer>© CNI</footer>
    </main>
  </body>
</html>
