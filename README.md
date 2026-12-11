<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>محاكاة قسم الأشعة السينية ثلاثية الأبعاد — Tech X-Ray</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #070b14;
      color: #f8fafc;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
    }

    #sim-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
      touch-action: none;
    }

    /* الشريط العلوي للتنقل بين الغرف والكاميرا */
    #top-bar {
      position: fixed;
      top: 12px;
      left: 12px;
      right: 12px;
      z-index: 30;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      pointer-events: none;
    }

    .nav-pill {
      pointer-events: auto;
      touch-action: manipulation;
      background: rgba(15, 23, 42, 0.88);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(56, 189, 248, 0.45);
      color: #f1f5f9;
      padding: 9px 14px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
      transition: transform 0.15s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .nav-pill:hover {
      background: rgba(2, 132, 199, 0.45);
      border-color: #38bdf8;
    }

    .nav-pill.active {
      background: linear-gradient(135deg, #0284c7, #0369a1);
      border-color: #7dd3fc;
      color: #ffffff;
    }

    #room-badge {
      pointer-events: none;
      margin-right: auto;
      background: rgba(15, 23, 42, 0.78);
      border: 1px solid rgba(251, 191, 36, 0.35);
      color: #fde68a;
      padding: 7px 13px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
    }

    /* عصا التحكم اليسرى للحركة */
    #move-stick-zone {
      position: fixed;
      bottom: 24px;
      left: 24px;
      width: 132px;
      height: 132px;
      z-index: 30;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }

    .stick-base {
      position: relative;
      width: 112px;
      height: 112px;
      border-radius: 50%;
      background: rgba(15, 23, 42, 0.55);
      border: 2px solid rgba(56, 189, 248, 0.45);
      box-shadow: inset 0 0 20px rgba(2, 132, 199, 0.25), 0 8px 24px rgba(0, 0, 0, 0.5);
      touch-action: none;
    }

    .stick-knob {
      position: absolute;
      top: 50%;
      left: 50%;
      width: 46px;
      height: 46px;
      margin-top: -23px;
      margin-left: -23px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #7dd3fc, #0284c7);
      border: 2px solid #e0f2fe;
      box-shadow: 0 4px 14px rgba(56, 189, 248, 0.65);
      transition: transform 0.05s linear;
    }

    .stick-label {
      margin-top: 6px;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.5px;
      color: rgba(226, 232, 240, 0.85);
    }

    /* عصا التحكم اليمنى للكاميرا 360° */
    #cam-stick-zone {
      position: fixed;
      bottom: 24px;
      right: 24px;
      width: 132px;
      height: 132px;
      z-index: 30;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }

    .cam-knob {
      position: absolute;
      top: 50%;
      left: 50%;
      width: 46px;
      height: 46px;
      margin-top: -23px;
      margin-left: -23px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #bae6fd, #0ea5e9);
      border: 2px solid #e0f2fe;
      box-shadow: 0 4px 14px rgba(14, 165, 233, 0.65);
      transition: transform 0.05s linear;
    }

    /* رسالة خطأ في حال تعذر تحميل مكتبة Three.js */
    #error-banner {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 99999;
      background: #0f172a;
      color: #f8fafc;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      text-align: center;
      padding: 24px;
    }

    /* التنسيق المتجاوب لشاشة DICOM في الوضع الطولي والأفقي */
    #dicom-result-viewer {
      max-height: 82vh !important;
      overflow-y: auto !important;
      box-sizing: border-box !important;
    }

    @media (orientation: landscape) and (max-height: 550px) {
      #dicom-result-viewer {
        top: 56px !important;
        left: 12px !important;
        width: 390px !important;
        max-width: 65vw !important;
        max-height: 78vh !important;
        padding: 6px 8px !important;
        display: grid !important;
        grid-template-columns: 135px 1fr !important;
        grid-template-rows: auto 1fr !important;
        gap: 6px !important;
        align-items: start !important;
      }
      #dicom-result-viewer[style*="display: none"] {
        display: none !important;
      }
      #dicom-result-viewer > div:first-child {
        grid-column: span 2 !important;
        margin-bottom: 0 !important;
      }
      #dicom-canvas {
        width: 135px !important;
        height: 135px !important;
      }
      #dicom-meta-info {
        margin-top: 0 !important;
        font-size: 9.5px !important;
      }
      #criteria-eval-box {
        grid-column: 2 !important;
        margin-top: -85px !important;
        padding-top: 4px !important;
        font-size: 9.5px !important;
      }
      #criteria-eval-box ul {
        margin-bottom: 4px !important;
        line-height: 1.25 !important;
      }
      #btn-finish-patient {
        padding: 5px !important;
        font-size: 10.5px !important;
      }
    }
  </style>
</head>
<body>
  <canvas id="sim-canvas"></canvas>

  <div id="error-banner">
    <h2 style="margin:0 0 10px;color:#38bdf8;">تعذر تحميل محرك الرسوميات ثلاثية الأبعاد</h2>
    <p style="margin:0;color:#cbd5e1;font-size:14px;">يرجى التحقق من الاتصال بالإنترنت وإعادة تحميل الصفحة.</p>
  </div>

  <!-- الشريط العلوي للتنقل بين الغرف والكاميرا -->
  <div id="top-bar">
    <button id="btn-room-xray" type="button" class="nav-pill">🩻 غرفة X-Ray</button>
    <button id="btn-room-ct" type="button" class="nav-pill">🌀 غرفة CT</button>
    <button id="btn-room-waiting" type="button" class="nav-pill">🪑 صالة الانتظار</button>
    <button id="btn-room-exterior" type="button" class="nav-pill">🏥 الساحة الخارجية</button>
    <button id="btn-cam-mode" type="button" class="nav-pill">🎥 3rd 360°</button>
    <button id="btn-unstuck" type="button" class="nav-pill">🔄 إعادة التموضع</button>
    <div id="room-badge">الموقع: الممر الرئيسي</div>
  </div>

  <!-- عصا التحكم اليسرى للحركة -->
  <div id="move-stick-zone">
    <div id="move-base" class="stick-base">
      <div id="move-knob" class="stick-knob"></div>
    </div>
    <div id="move-label" class="stick-label">MOVE 0%</div>
  </div>

  <!-- عصا التحكم اليمنى للكاميرا 360° -->
  <div id="cam-stick-zone">
    <div id="cam-base" class="stick-base">
      <div id="cam-knob" class="cam-knob"></div>
    </div>
    <div class="stick-label">CAMERA 360°</div>
  </div>

  <!-- شاشة البداية الترحيبية المتجاوبة (Tech X-Ray Splash Screen) -->
  <script>
    (function () {
      const styleTag = document.createElement('style');
      styleTag.textContent = `
        #tech-xray-splash {
          position: fixed;
          inset: 0;
          background-color: #0b192c;
          display: flex;
          flex-direction: column;
          align-items: center;
          justify-content: center;
          z-index: 999999;
          padding: 16px;
          box-sizing: border-box;
          text-align: center;
          font-family: "Segoe UI", Tahoma, Arial, sans-serif;
          transition: opacity 0.5s ease, visibility 0.5s ease;
          overflow: hidden;
        }
        #tech-xray-splash .splash-card {
          background: #ffffff;
          border-radius: 24px;
          padding: 20px 28px 18px;
          width: 100%;
          max-width: 330px;
          box-shadow: 0 15px 35px rgba(0,0,0,0.45);
          margin-bottom: 18px;
          box-sizing: border-box;
        }
        #tech-xray-splash .splash-svg {
          width: 155px;
          height: 125px;
          display: block;
          margin: 0 auto 8px;
        }
        #tech-xray-splash .card-title { font-size: 32px; font-weight: 800; line-height: 1.1; direction: ltr; }
        #tech-xray-splash .main-title { font-size: 28px; font-weight: 800; color: #ffffff; margin-bottom: 6px; direction: ltr; }
        #tech-xray-splash .sub-en { font-size: 14px; font-weight: 600; color: #76c2d6; letter-spacing: 1.8px; margin-bottom: 8px; direction: ltr; }
        #tech-xray-splash .sub-ar { font-size: 15px; color: #e2e8f0; margin-bottom: 20px; font-weight: 500; }
        #tech-xray-splash .start-btn {
          background: rgba(118, 194, 214, 0.12);
          color: #ffffff;
          border: 2px solid #5ba8be;
          border-radius: 50px;
          padding: 12px 40px;
          font-size: 19px;
          font-weight: bold;
          cursor: pointer;
          display: inline-flex;
          align-items: center;
          gap: 10px;
          box-shadow: 0 0 20px rgba(118, 194, 214, 0.25);
          transition: transform 0.2s ease, background 0.2s ease;
          touch-action: manipulation;
        }
        #tech-xray-splash .start-btn:hover {
          background: rgba(118, 194, 214, 0.25);
          transform: scale(1.04);
        }

        /* التعديل التلقائي عند تدوير الشاشة للوضع الأفقي (Landscape) */
        @media (orientation: landscape) and (max-height: 550px) {
          #tech-xray-splash {
            flex-direction: row;
            justify-content: center;
            gap: 32px;
            padding: 12px 24px;
          }
          #tech-xray-splash .splash-card {
            max-width: 240px;
            padding: 14px 20px;
            margin-bottom: 0;
          }
          #tech-xray-splash .splash-svg {
        .splash-info-col {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
          }
          #tech-xray-splash .main-title { font-size: 24px; margin-bottom: 4px; }
          #tech-xray-splash .sub-en { font-size: 12px; margin-bottom: 6px; }
          #tech-xray-splash .sub-ar { font-size: 13px; margin-bottom: 14px; }
          #tech-xray-splash .start-btn { padding: 9px 30px; font-size: 16px; }
          #splash-author-name { margin-top: 10px !important; font-size: 12.5px !important; }
        }
      `;
      document.head.appendChild(styleTag);

      const splashOverlay = document.createElement('div');
      splashOverlay.id = 'tech-xray-splash';
      splashOverlay.innerHTML = `
        <div class="splash-card">
          <svg class="splash-svg" viewBox="0 0 220 180">
            <polygon points="45,15 80,15 175,165 140,165" fill="#13243a"/>
            <polygon points="140,15 175,15 80,165 45,165" fill="#76c2d6"/>
            <polygon points="92,90 128,90 145,118 75,118" fill="#13243a"/>
            <g fill="#ffffff" stroke="#13243a" stroke-width="2.5" stroke-linejoin="round">
              <circle cx="105" cy="40" r="18"/>
              <rect x="93" y="50" width="14" height="12" rx="3"/>
              <circle cx="98" cy="40" r="4" fill="#13243a"/>
              <rect x="101" y="64" width="8" height="82" rx="3"/>
              <path d="M109,72 Q134,74 132,84 Q118,86 109,82" />
              <path d="M109,86 Q138,88 135,98 Q120,100 109,96" />
              <path d="M109,100 Q136,102 132,112 Q118,114 109,110" />
              <path d="M109,114 Q130,116 126,124 Q115,126 109,122" />
            </g>
          </svg>
          <div class="card-title">
            <span style="color:#13243a;">Tech </span><span style="color:#76c2d6;">X</span><span style="color:#13243a;">-Ray</span>
          </div>
        </div>

        <div class="splash-info-col">
          <div class="main-title">Tech <span style="color:#76c2d6;">X-Ray</span></div>
          <div class="sub-en">RADIOLOGY SIMULATION</div>
          <div class="sub-ar">محاكاة الأشعة الطبية التفاعلية</div>
          <button id="btn-start-simulation" type="button" class="start-btn">
            <span>يلا بينا نبلش</span>
            <span>🚀</span>
          </button>
          <div id="splash-author-name" style="margin-top:14px; font-size:14px; font-weight:600; color:#94a3b8; letter-spacing:0.8px; direction:ltr; font-family:'Segoe UI', Tahoma, Arial, sans-serif;">
            Created by <span style="color:#76c2d6; font-weight:800;">Shareef Hussen</span>
          </div>
        </div>
      `;
      document.body.appendChild(splashOverlay);

      const startBtn = document.getElementById('btn-start-simulation');
      startBtn.onclick = function () {
        splashOverlay.style.opacity = '0';
        splashOverlay.style.visibility = 'hidden';
        setTimeout(function () {
          splashOverlay.remove();
          styleTag.remove();
        }, 550);
      };
    })();
  </script>

  <!-- مكتبة Three.js r128 مع رابط احتياطي -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    if (typeof THREE === 'undefined') {
      document.write('<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"><\/script>');
    }
  </script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js"></script>
  <script>
    (function () {
      'use strict';

      if (typeof THREE === 'undefined') {
        const errBanner = document.getElementById('error-banner');
        if (errBanner) errBanner.style.display = 'flex';
        return;
      }

      // =========================================================
      // 1. تهيئة المشهد والكاميرا والريندر (UE5 Style Setup)
      // =========================================================
      const canvas = document.getElementById('sim-canvas');
      const scene = new THREE.Scene();
      scene.background = new THREE.Color(0xcbd5e1);
      scene.fog = new THREE.FogExp2(0xcbd5e1, 0.008);

      const camera = new THREE.PerspectiveCamera(58, window.innerWidth / window.innerHeight, 0.1, 160);
      camera.position.set(0, 3.2, 6.5);

      let renderer;
      try {
        renderer = new THREE.WebGLRenderer({ canvas: canvas, antialias: true, powerPreference: 'high-performance' });
      } catch (e) {
        const errBanner = document.getElementById('error-banner');
        if (errBanner) errBanner.style.display = 'flex';
        return;
      }

      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      renderer.toneMapping = THREE.ACESFilmicToneMapping;
      renderer.toneMappingExposure = 1.3;

      function updateRendererSize() {
        const w = window.innerWidth || document.documentElement.clientWidth || 800;
        const h = window.innerHeight || document.documentElement.clientHeight || 600;
        camera.aspect = w / h;
        camera.updateProjectionMatrix();
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.5));
        renderer.setSize(w, h, false);
      }

      // =========================================================
      // 2. الإضاءة والأرضية الطبية العاكسة
      // =========================================================
      const hemiLight = new THREE.HemisphereLight(0xf8fafc, 0x334155, 1.05);
      scene.add(hemiLight);

      const mainCeilingLight = new THREE.DirectionalLight(0xffffff, 1.85);
      mainCeilingLight.position.set(16, 26, 20);
      mainCeilingLight.castShadow = true;
      mainCeilingLight.shadow.mapSize.width = 2048;
      mainCeilingLight.shadow.mapSize.height = 2048;
      mainCeilingLight.shadow.camera.near = 1;
      mainCeilingLight.shadow.camera.far = 85;
      const d = 28;
      mainCeilingLight.shadow.camera.left = -d;
      mainCeilingLight.shadow.camera.right = d;
      mainCeilingLight.shadow.camera.top = d;
      mainCeilingLight.shadow.camera.bottom = -d;
      scene.add(mainCeilingLight);

      const xrayRoomLight = new THREE.PointLight(0xe0f2fe, 1.0, 18);
      xrayRoomLight.position.set(0, 3.4, -10.5);
      scene.add(xrayRoomLight);

      const ctRoomLight = new THREE.PointLight(0xe0f2fe, 1.0, 18);
      ctRoomLight.position.set(11, 3.4, -10.5);
      scene.add(ctRoomLight);

      // الأرضية الداخلية المصقولة
      const hospitalFloor = new THREE.Mesh(
        new THREE.PlaneGeometry(34, 30),
        new THREE.MeshPhysicalMaterial({
          color: 0x334155,
          roughness: 0.22,
          metalness: 0.1,
          clearcoat: 0.75,
          clearcoatRoughness: 0.15
        })
      );
      hospitalFloor.rotation.x = -Math.PI / 2;
      hospitalFloor.position.set(4.5, 0.01, -4.5);
      hospitalFloor.receiveShadow = true;
      scene.add(hospitalFloor);

      // الأرضية الخارجية المحيطة
      const groundPlane = new THREE.Mesh(
        new THREE.PlaneGeometry(140, 140),
        new THREE.MeshStandardMaterial({ color: 0x64748b, roughness: 0.85 })
      );
      groundPlane.rotation.x = -Math.PI / 2;
      groundPlane.receiveShadow = true;
      scene.add(groundPlane);

      // =========================================================
      // 2.5 البيئة الخارجية المحيطة (السماء، الشوارع، المواقف، الأفق)
      // =========================================================
      (function buildExteriorEnvironment() {
        const envGroup = new THREE.Group();
        scene.add(envGroup);

        // 1. سماء نهارية واقعية متدرجة (Sky Dome) مع سحب خفيفة
        const skyCanvas = document.createElement('canvas');
        skyCanvas.width = 512;
        skyCanvas.height = 512;
        const sctx = skyCanvas.getContext('2d');

        const skyGrad = sctx.createLinearGradient(0, 0, 0, 512);
        skyGrad.addColorStop(0.0, '#1e60a8');
        skyGrad.addColorStop(0.45, '#6cb4ee');
        skyGrad.addColorStop(0.55, '#dbeafe');
        skyGrad.addColorStop(1.0, '#cbd5e1');
        sctx.fillStyle = skyGrad;
        sctx.fillRect(0, 0, 512, 512);

        sctx.fillStyle = 'rgba(255, 255, 255, 0.35)';
        for (let i = 0; i < 18; i++) {
          const cx = (i * 73) % 512;
          const cy = 90 + (i % 5) * 28;
          sctx.beginPath();
          sctx.ellipse(cx, cy, 48, 12, 0, 0, Math.PI * 2);
          sctx.fill();
        }

        const skyTex = new THREE.CanvasTexture(skyCanvas);
        const skyDome = new THREE.Mesh(
          new THREE.SphereGeometry(145, 32, 24),
          new THREE.MeshBasicMaterial({ map: skyTex, side: THREE.BackSide, fog: false })
        );
        envGroup.add(skyDome);

        scene.fog = new THREE.FogExp2(0xdbeafe, 0.006);

        // 2. الخامات الخارجية (إسفلت، خطوط مرورية، عشب)
        const asphaltMat = new THREE.MeshStandardMaterial({ color: 0x262932, roughness: 0.85 });
        const lineWhiteMat = new THREE.MeshBasicMaterial({ color: 0xf8fafc });
        const lawnMat = new THREE.MeshStandardMaterial({ color: 0x3f7030, roughness: 0.9 });

        const outerGrass = new THREE.Mesh(new THREE.PlaneGeometry(260, 260), lawnMat);
        outerGrass.rotation.x = -Math.PI / 2;
        outerGrass.position.y = -0.02;
        outerGrass.receiveShadow = true;
        envGroup.add(outerGrass);

        // 3. الشارع الدائري المحيط بالدوار (مركز الدوار عند x = 4.3, z = 18.8)
        const rbX = 4.3;
        const rbZ = 18.8;
        const ringRoad = new THREE.Mesh(new THREE.RingGeometry(3.65, 9.2, 48), asphaltMat);
        ringRoad.rotation.x = -Math.PI / 2;
        ringRoad.position.set(rbX, 0.015, rbZ);
        ringRoad.receiveShadow = true;
        envGroup.add(ringRoad);

        const dashedRing = new THREE.Mesh(new THREE.RingGeometry(6.35, 6.5, 48), lineWhiteMat);
        dashedRing.rotation.x = -Math.PI / 2;
        dashedRing.position.set(rbX, 0.02, rbZ);
        envGroup.add(dashedRing);

        // الشارع الرئيسي العرضي والجانبيان حول المستشفى
        const mainAvenue = new THREE.Mesh(new THREE.PlaneGeometry(140, 10), asphaltMat);
        mainAvenue.rotation.x = -Math.PI / 2;
        mainAvenue.position.set(rbX, 0.012, rbZ);
        mainAvenue.receiveShadow = true;
        envGroup.add(mainAvenue);

        const sideRoadL = new THREE.Mesh(new THREE.PlaneGeometry(8.5, 95), asphaltMat);
        sideRoadL.rotation.x = -Math.PI / 2;
        sideRoadL.position.set(-18, 0.012, -2);
        envGroup.add(sideRoadL);

        const sideRoadR = new THREE.Mesh(new THREE.PlaneGeometry(8.5, 95), asphaltMat);
        sideRoadR.rotation.x = -Math.PI / 2;
        sideRoadR.position.set(32, 0.012, -2);
        envGroup.add(sideRoadR);

        for (let x = -60; x <= 70; x += 5) {
          if (Math.abs(x - rbX) < 10) continue;
          const dash = new THREE.Mesh(new THREE.PlaneGeometry(2.4, 0.18), lineWhiteMat);
          dash.rotation.x = -Math.PI / 2;
          dash.position.set(x, 0.02, rbZ);
          envGroup.add(dash);
        }

        // 4. موقف سيارات المراجعين (Visitors Parking Lot) على يمين المبنى بعيداً عن الجدار الخارجي
        const parkX = 24.5;
        const parkZ = 6.5;
        const parkingLot = new THREE.Mesh(new THREE.PlaneGeometry(11, 14), asphaltMat);
        parkingLot.rotation.x = -Math.PI / 2;
        parkingLot.position.set(parkX, 0.015, parkZ);
        envGroup.add(parkingLot);

        for (let i = 0; i <= 6; i++) {
          const line = new THREE.Mesh(new THREE.PlaneGeometry(4.2, 0.12), lineWhiteMat);
          line.rotation.x = -Math.PI / 2;
          line.position.set(parkX - 2.5, 0.022, parkZ - 6 + i * 2.0);
          envGroup.add(line);
        }

        function addParkedCar(x, z, colorHex) {
          const car = new THREE.Group();
          car.position.set(x, 0, z);

          const bodyMat = new THREE.MeshStandardMaterial({ color: colorHex, roughness: 0.25, metalness: 0.7 });
          const glassMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.1, metalness: 0.9 });
          const tireMat = new THREE.MeshStandardMaterial({ color: 0x111111, roughness: 0.8 });

          const chassis = new THREE.Mesh(new THREE.BoxGeometry(3.6, 0.65, 1.65), bodyMat);
          chassis.position.y = 0.55;
          chassis.castShadow = true;

          const cabin = new THREE.Mesh(new THREE.BoxGeometry(2.0, 0.55, 1.45), glassMat);
          cabin.position.set(-0.15, 1.1, 0);

          [[-1.1, 0.82], [1.1, 0.82], [-1.1, -0.82], [1.1, -0.82]].forEach(function (pair) {
            const wheel = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.32, 0.22, 16), tireMat);
            wheel.rotation.x = Math.PI / 2;
            wheel.position.set(pair[0], 0.32, pair[1]);
            car.add(wheel);
          });

          car.add(chassis, cabin);
          envGroup.add(car);
        }

        addParkedCar(parkX - 2.5, parkZ - 5.0, 0xf8fafc);
        addParkedCar(parkX - 2.5, parkZ - 1.0, 0x334155);
        addParkedCar(parkX - 2.5, parkZ + 3.0, 0x0284c7);

        // 5. مباني المستشفى والأبراج البعيدة في المحيط (Distant Buildings)
        const distantBuildingMat1 = new THREE.MeshStandardMaterial({ color: 0xd6d3cb, roughness: 0.6 });
        const distantBuildingMat2 = new THREE.MeshStandardMaterial({ color: 0x94a3b8, roughness: 0.4, metalness: 0.3 });
        const windowStripMat = new THREE.MeshBasicMaterial({ color: 0x38bdf8 });

        const skylineConfigs = [
          { x: -38, z: -28, w: 18, h: 24, d: 14, mat: distantBuildingMat1 },
          { x: 4.3, z: -42, w: 32, h: 30, d: 16, mat: distantBuildingMat2 },
          { x: 46, z: -26, w: 20, h: 22, d: 14, mat: distantBuildingMat1 },
          { x: -42, z: 18, w: 16, h: 18, d: 18, mat: distantBuildingMat2 },
          { x: 48, z: 20, w: 18, h: 20, d: 16, mat: distantBuildingMat1 },
          { x: 4.3, z: 52, w: 36, h: 26, d: 15, mat: distantBuildingMat2 }
        ];

        skylineConfigs.forEach(function (b) {
          const bMesh = new THREE.Mesh(new THREE.BoxGeometry(b.w, b.h, b.d), b.mat);
          bMesh.position.set(b.x, b.h / 2, b.z);
          envGroup.add(bMesh);

          for (let wy = 4; wy < b.h - 2; wy += 4) {
            const win = new THREE.Mesh(new THREE.BoxGeometry(b.w + 0.2, 0.8, b.d + 0.2), windowStripMat);
            win.position.set(b.x, wy, b.z);
            envGroup.add(win);
          }
        });

        // 6. أشجار على جوانب الطريق
        const trunkMat = new THREE.MeshStandardMaterial({ color: 0x5c4033, roughness: 0.9 });
        const leavesMat = new THREE.MeshStandardMaterial({ color: 0x2d5a27, roughness: 0.8 });

        function addTree(x, z) {
          const tree = new THREE.Group();
          tree.position.set(x, 0, z);
          const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.28, 3.2, 10), trunkMat);
          trunk.position.y = 1.6;
          const crown = new THREE.Mesh(new THREE.ConeGeometry(1.6, 3.5, 12), leavesMat);
          crown.position.y = 4.2;
          tree.add(trunk, crown);
          envGroup.add(tree);
        }

        [[-12, 11], [-12, 25], [19, 25], [-12, -2], [22, -2]].forEach(function (pos) {
          addTree(pos[0], pos[1]);
        });
      })();

      // =========================================================
      // 3. نظام التصادم الصلب والأبواب المزدوجة 2026
      // =========================================================
      const solidColliders = [];
      const doubleModernDoors = [];

      function makeWallSolid(mesh, isDoor) {
        mesh.updateMatrixWorld(true);
        const box = new THREE.Box3().setFromObject(mesh);
        const entry = { mesh: mesh, box: box, isDoor: !!isDoor, isOpen: false };
        solidColliders.push(entry);
        return entry;
      }

      function createSignTexture(titleText, subtitleText) {
        const c = document.createElement('canvas');
        c.width = 512;
        c.height = 140;
        const ctx = c.getContext('2d');
        ctx.fillStyle = '#0f172a';
        ctx.fillRect(0, 0, 512, 140);
        ctx.strokeStyle = '#38bdf8';
        ctx.lineWidth = 6;
        ctx.strokeRect(4, 4, 504, 132);
        ctx.fillStyle = '#38bdf8';
        ctx.font = 'bold 42px Arial';
        ctx.textAlign = 'center';
        ctx.fillText(titleText, 256, 65);
        if (subtitleText) {
          ctx.fillStyle = '#e2e8f0';
          ctx.font = 'bold 22px Arial';
          ctx.fillText(subtitleText, 256, 108);
        }
        return new THREE.CanvasTexture(c);
      }

      function createModern2026DoubleDoor(x, z, labelText, width, depth, rotY) {
        const w = width || 3.4;
        const d = depth || 0.25;
        const doorGroup = new THREE.Group();
        doorGroup.position.set(x, 0, z);
        doorGroup.rotation.y = rotY || 0;
        scene.add(doorGroup);

        const frameMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.3, metalness: 0.7 });
        const glassMat = new THREE.MeshPhysicalMaterial({
          color: 0x7dd3fc,
          roughness: 0.1,
          transparent: true,
          opacity: 0.55
        });

        // العتبة العلوية واللوحة المضيئة
        const header = new THREE.Mesh(new THREE.BoxGeometry(w + 0.4, 0.55, d + 0.12), frameMat);
        header.position.set(0, 2.85, 0);
        doorGroup.add(header);

        const signMesh = new THREE.Mesh(
          new THREE.PlaneGeometry(w * 0.85, 0.45),
          new THREE.MeshBasicMaterial({ map: createSignTexture(labelText, 'AUTOMATIC DOOR'), side: THREE.DoubleSide })
        );
        signMesh.position.set(0, 2.85, d / 2 + 0.08);
        doorGroup.add(signMesh);

        const signMeshBack = signMesh.clone();
        signMeshBack.position.set(0, 2.85, -(d / 2 + 0.08));
        signMeshBack.rotation.y = Math.PI;
        doorGroup.add(signMeshBack);

        // ضلفتا الباب الزجاجي
        const leafW = w / 2 - 0.04;
        const leftGroup = new THREE.Group();
        leftGroup.position.set(-leafW / 2, 1.3, 0);
        const leftMesh = new THREE.Mesh(new THREE.BoxGeometry(leafW, 2.55, 0.08), glassMat);
        leftGroup.add(leftMesh);
        doorGroup.add(leftGroup);

        const rightGroup = new THREE.Group();
        rightGroup.position.set(leafW / 2, 1.3, 0);
        const rightMesh = new THREE.Mesh(new THREE.BoxGeometry(leafW, 2.55, 0.08), glassMat);
        rightGroup.add(rightMesh);
        doorGroup.add(rightGroup);

        doorGroup.updateMatrixWorld(true);
        const leftCollider = makeWallSolid(leftMesh, true);
        const rightCollider = makeWallSolid(rightMesh, true);

        doubleModernDoors.push({
          system: doorGroup,
          triggerDistance: 4.2,
          left: { group: leftGroup, mesh: leftMesh, closedX: -leafW / 2, openX: -leafW * 1.45, collider: leftCollider },
          right: { group: rightGroup, mesh: rightMesh, closedX: leafW / 2, openX: leafW * 1.45, collider: rightCollider }
        });
      }

      // إنشاء أبواب الغرف والمدخل الرئيسي
      createModern2026DoubleDoor(0, -5, 'غرفة X-Ray', 3.4, 0.25, 0);
      createModern2026DoubleDoor(11, -5, 'غرفة CT', 3.4, 0.25, 0);
      createModern2026DoubleDoor(4.3, 6.8, 'مدخل Tech X-Ray', 3.4, 0.25, 0);

      // =========================================================
      // 4. بناء مبنى Tech X-Ray الخارجي المطابق للتصميم
      // =========================================================
      function buildTechXRayExteriorBuilding(posX, posZ) {
        const clinicGroup = new THREE.Group();
        clinicGroup.position.set(posX, 0, posZ);
        scene.add(clinicGroup);

        const whitePanelMat = new THREE.MeshStandardMaterial({ color: 0xebeae6, roughness: 0.4, metalness: 0.05 });
        const lowerWallMat = new THREE.MeshStandardMaterial({ color: 0xd6d3cb, roughness: 0.5 });
        const darkBlueTrimMat = new THREE.MeshStandardMaterial({ color: 0x1e3a5f, roughness: 0.3, metalness: 0.6 });
        const woodSidingMat = new THREE.MeshStandardMaterial({ color: 0x9c663b, roughness: 0.45 });
        const glassMat = new THREE.MeshPhysicalMaterial({
          color: 0x88c0d0,
          roughness: 0.1,
          transparent: true,
          opacity: 0.6
        });
        const metalRailMat = new THREE.MeshStandardMaterial({ color: 0xb0b5ba, roughness: 0.25, metalness: 0.85 });
        const concreteMat = new THREE.MeshStandardMaterial({ color: 0xc2c0ba, roughness: 0.8 });
        const grassMat = new THREE.MeshStandardMaterial({ color: 0x4a7c36, roughness: 0.9 });

        function addExtPart(w, h, d, x, y, z, mat, solid) {
          const mesh = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
          mesh.position.set(x, y, z);
          mesh.castShadow = true;
          mesh.receiveShadow = true;
          clinicGroup.add(mesh);
          if (solid) makeWallSolid(mesh, false);
          return mesh;
        }

        // الكتلة المركزية المرتفعة
        addExtPart(1.6, 6.2, 2.2, -3.6, 3.1, 0, whitePanelMat, true);
        addExtPart(1.6, 6.2, 2.2, 3.6, 3.1, 0, whitePanelMat, true);
        addExtPart(8.8, 2.3, 2.2, 0, 5.05, 0, whitePanelMat, false);
        addExtPart(9.0, 0.2, 2.4, 0, 6.25, 0, darkBlueTrimMat, false);

        // تجويف المدخل الخشبي
        addExtPart(5.6, 1.1, 0.3, 0, 3.45, 0.7, woodSidingMat, false);
        addExtPart(1.6, 2.9, 0.3, 2.0, 1.45, 0.7, woodSidingMat, true);
        addExtPart(0.8, 2.9, 0.3, -2.4, 1.45, 0.7, woodSidingMat, true);

        // المظلة الزجاجية والمعدنية فوق المدخل
        addExtPart(6.2, 0.15, 2.2, 0.2, 3.65, 1.8, darkBlueTrimMat, false);
        addExtPart(6.0, 0.05, 2.0, 0.2, 3.73, 1.8, glassMat, false);

        // لافتة الواجهة الرئيسية Tech X-Ray
        function createExteriorLogoTex(isSmall) {
          const c = document.createElement('canvas');
          c.width = 1024;
          c.height = 320;
          const ctx = c.getContext('2d');
          ctx.fillStyle = isSmall ? '#dcdad5' : '#ebeae6';
          ctx.fillRect(0, 0, 1024, 320);

          ctx.font = 'bold 210px Arial';
          ctx.fillStyle = '#1e3a5f';
          ctx.fillText('X', 110, 230);

          ctx.strokeStyle = '#38bdf8';
          ctx.lineWidth = 18;
          ctx.beginPath();
          ctx.moveTo(125, 75);
          ctx.lineTo(255, 235);
          ctx.stroke();

          ctx.font = 'bold 105px Arial';
          ctx.fillStyle = '#1e3a5f';
          ctx.fillText('Tech X-Ray', 290, 175);

          if (!isSmall) {
            ctx.font = 'bold 34px Arial';
            ctx.fillStyle = '#334155';
            ctx.fillText('DIAGNOSTIC IMAGING CLINIC', 295, 225);
          }
          return new THREE.CanvasTexture(c);
        }

        const mainSignMesh = new THREE.Mesh(
          new THREE.PlaneGeometry(5.6, 1.7),
          new THREE.MeshBasicMaterial({ map: createExteriorLogoTex(false) })
        );
        mainSignMesh.position.set(0.1, 5.05, 1.12);
        clinicGroup.add(mainSignMesh);

        // الأجنحة الجانبية
        addExtPart(7.0, 4.8, 1.8, -7.9, 2.4, -0.2, lowerWallMat, true);
        addExtPart(7.2, 0.18, 2.0, -7.9, 4.85, -0.2, darkBlueTrimMat, false);
        addExtPart(7.5, 4.8, 1.8, 8.15, 2.4, -0.2, lowerWallMat, true);
        addExtPart(7.7, 0.18, 2.0, 8.15, 4.85, -0.2, darkBlueTrimMat, false);

        // المنصة والمنحدر والدرابزين
        addExtPart(6.5, 0.18, 2.2, -0.3, 0.09, 1.9, concreteMat, false);
        const ramp = addExtPart(4.5, 0.12, 1.4, -5.0, 0.08, 2.2, concreteMat, false);
        ramp.rotation.z = 0.05;
        const rail = addExtPart(4.6, 0.06, 0.06, -5.0, 0.95, 2.85, metalRailMat, false);
        rail.rotation.z = 0.05;

        // اللافتة الأرضية الصغيرة
        addExtPart(2.6, 0.5, 0.6, 6.8, 0.25, 3.4, concreteMat, true);
        addExtPart(2.4, 1.1, 0.45, 6.8, 1.05, 3.4, whitePanelMat, true);
        const smallSignFace = new THREE.Mesh(
          new THREE.PlaneGeometry(2.2, 0.9),
          new THREE.MeshBasicMaterial({ map: createExteriorLogoTex(true) })
        );
        smallSignFace.position.set(6.8, 1.05, 3.64);
        clinicGroup.add(smallSignFace);

        // المسطحات الخضراء والرصيف الأمامي
        addExtPart(10, 0.08, 4.5, 8.5, 0.04, 3.4, grassMat, false);
        addExtPart(28, 0.1, 3.2, 0, 0.05, 6.2, concreteMat, false);
      }

      buildTechXRayExteriorBuilding(4.5, 6.2);

      // =========================================================
      // 4.5 الدوار الخارجي ولوحة Tech X-Ray والأعلام المتحركة بالرياح
      // =========================================================
      (function buildExteriorRoundaboutAndFlags() {
        // إحداثيات الدوار في الساحة الأمامية أمام المدخل (البوابة عند x = 4.3, z = 6.8)
        const roundaboutX = 4.3;
        const roundaboutZ = 18.8;

        const roundaboutGroup = new THREE.Group();
        roundaboutGroup.position.set(roundaboutX, 0, roundaboutZ);
        scene.add(roundaboutGroup);

        // 1. أرضية الدوار الدائرية والرصيف المخطط (أزرق وأسود)
        const radius = 3.6;
        const asphaltMat = new THREE.MeshStandardMaterial({ color: 0x262930, roughness: 0.85 });
        const innerPad = new THREE.Mesh(new THREE.CylinderGeometry(radius - 0.15, radius - 0.15, 0.16, 48), asphaltMat);
        innerPad.position.y = 0.08;
        innerPad.receiveShadow = true;
        roundaboutGroup.add(innerPad);

        const blueCurbMat = new THREE.MeshStandardMaterial({ color: 0x1d4ed8, roughness: 0.5 });
        const blackCurbMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.5 });
        const segments = 36;
        const arcAngle = (Math.PI * 2) / segments;

        for (let i = 0; i < segments; i++) {
          const curbMat = (i % 2 === 0) ? blackCurbMat : blueCurbMat;
          const curbGeo = new THREE.CylinderGeometry(radius, radius + 0.05, 0.18, 4, 1, false, i * arcAngle, arcAngle * 0.96);
          const curbMesh = new THREE.Mesh(curbGeo, curbMat);
          curbMesh.position.y = 0.09;
          roundaboutGroup.add(curbMesh);
        }

        // 2. القاعدة الرخامية الداكنة والحوامل المعدنية المائلة
        const marbleMat = new THREE.MeshStandardMaterial({ color: 0x0b131e, roughness: 0.2, metalness: 0.6 });
        const metalStandMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.3, metalness: 0.85 });

        const plinthBase = new THREE.Mesh(new THREE.BoxGeometry(3.2, 0.25, 1.5), marbleMat);
        plinthBase.position.set(0, 0.28, 0.2);
        plinthBase.castShadow = true;
        roundaboutGroup.add(plinthBase);

        [-1.1, -0.4, 0.4, 1.1].forEach(function (xOff) {
          const bracket = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.45, 0.12), metalStandMat);
          bracket.position.set(xOff, 0.55, 0.25);
          bracket.rotation.x = -0.2;
          roundaboutGroup.add(bracket);
        });

        // 3. رسم لوحة Tech X-Ray مع شعار الهيكل العظمي (Canvas Texture)
        const signCanvas = document.createElement('canvas');
        signCanvas.width = 1024;
        signCanvas.height = 640;
        const ctx = signCanvas.getContext('2d');

        ctx.fillStyle = '#f8fafc';
        ctx.fillRect(0, 0, 1024, 640);

        // حرف X المطابق للشعار
        ctx.beginPath();
        ctx.moveTo(360, 55);
        ctx.lineTo(435, 55);
        ctx.lineTo(660, 415);
        ctx.lineTo(585, 415);
        ctx.fillStyle = '#13243a';
        ctx.fill();

        ctx.beginPath();
        ctx.moveTo(585, 55);
        ctx.lineTo(660, 55);
        ctx.lineTo(435, 415);
        ctx.lineTo(360, 415);
        ctx.fillStyle = '#76c2d6';
        ctx.fill();

        // الجمجمة والعمود الفقري والأضلاع في المنتصف
        ctx.fillStyle = '#ffffff';
        ctx.strokeStyle = '#13243a';
        ctx.lineWidth = 6;
        ctx.beginPath();
        ctx.arc(505, 115, 36, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        ctx.fillRect(496, 152, 18, 210);
        ctx.strokeRect(496, 152, 18, 210);

        for (let r = 0; r < 5; r++) {
          ctx.beginPath();
          ctx.ellipse(535, 185 + r * 32, 34 - r * 2, 10, 0.1, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
        }

        // نص Tech X-Ray العريض في الأسفل
        ctx.font = 'bold 115px Arial, sans-serif';
        ctx.textAlign = 'center';
        ctx.fillStyle = '#13243a';
        ctx.fillText('Tech X-Ray', 512, 545);

        const signTex = new THREE.CanvasTexture(signCanvas);
        signTex.anisotropy = 4;

        // مجسم اللوحة المائلة للخلف قليلاً
        const signBoardGroup = new THREE.Group();
        signBoardGroup.position.set(0, 1.55, 0.2);
        signBoardGroup.rotation.x = -0.18;

        const boardFrame = new THREE.Mesh(new THREE.BoxGeometry(2.95, 1.85, 0.14), metalStandMat);
        boardFrame.castShadow = true;
        const boardFront = new THREE.Mesh(new THREE.PlaneGeometry(2.8, 1.7), new THREE.MeshBasicMaterial({ map: signTex }));
        boardFront.position.z = 0.075;

        const boardBack = new THREE.Mesh(new THREE.PlaneGeometry(2.8, 1.7), new THREE.MeshBasicMaterial({ map: signTex }));
        boardBack.position.z = -0.075;
        boardBack.rotation.y = Math.PI;

        signBoardGroup.add(boardFrame, boardFront, boardBack);
        roundaboutGroup.add(signBoardGroup);

        // 4. ساريات الأعلام والأعلام المتحركة بواقعية (Animated Waving Flags)
        const poleMat = new THREE.MeshStandardMaterial({ color: 0xcbd5e1, roughness: 0.2, metalness: 0.9 });
        const animatedFlags = [];

        function createFlagTexture(isJordanFlag) {
          const fc = document.createElement('canvas');
          fc.width = 512;
          fc.height = 256;
          const fctx = fc.getContext('2d');

          if (isJordanFlag) {
            fctx.fillStyle = '#0f172a';
            fctx.fillRect(0, 0, 512, 85);
            fctx.fillStyle = '#ffffff';
            fctx.fillRect(0, 85, 512, 86);
            fctx.fillStyle = '#15803d';
            fctx.fillRect(0, 171, 512, 85);

            fctx.beginPath();
            fctx.moveTo(0, 0);
            fctx.lineTo(200, 128);
            fctx.lineTo(0, 256);
            fctx.fillStyle = '#dc2626';
            fctx.fill();

            fctx.fillStyle = '#ffffff';
            fctx.font = 'bold 34px Arial';
            fctx.fillText('★', 55, 140);
          } else {
            fctx.fillStyle = '#1e3a8a';
            fctx.fillRect(0, 0, 512, 256);
            fctx.fillStyle = '#38bdf8';
            fctx.fillRect(0, 110, 512, 36);
          }
          return new THREE.CanvasTexture(fc);
        }

        const polesConfig = [
          { x: -1.15, z: -0.65, h: 4.8, jordan: true, phase: 0 },
          { x: 0.0, z: -0.85, h: 5.2, jordan: false, phase: 1.5 },
          { x: 1.15, z: -0.65, h: 4.8, jordan: true, phase: 3.0 }
        ];

        polesConfig.forEach(function (p) {
          const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.035, 0.045, p.h, 12), poleMat);
          pole.position.set(p.x, p.h / 2 + 0.15, p.z);
          pole.castShadow = true;
          roundaboutGroup.add(pole);

          const finial = new THREE.Mesh(
            new THREE.SphereGeometry(0.06, 12, 12),
            new THREE.MeshStandardMaterial({ color: 0xeab308, metalness: 0.9 })
          );
          finial.position.set(p.x, p.h + 0.18, p.z);
          roundaboutGroup.add(finial);

          const flagW = 1.45;
          const flagH = 0.85;
          const flagGeo = new THREE.PlaneGeometry(flagW, flagH, 24, 12);
          flagGeo.translate(flagW / 2, 0, 0);

          const flagMat = new THREE.MeshStandardMaterial({
            map: createFlagTexture(p.jordan),
            side: THREE.DoubleSide,
            roughness: 0.6
          });

          const flagMesh = new THREE.Mesh(flagGeo, flagMat);
          flagMesh.position.set(p.x, p.h - 0.35, p.z);
          flagMesh.rotation.y = 0.35;
          roundaboutGroup.add(flagMesh);

          animatedFlags.push({ mesh: flagMesh, phase: p.phase });
        });

        // تسجيل الدوار في نظام التصادم الصلب
        roundaboutGroup.updateMatrixWorld(true);
        makeWallSolid(innerPad, false);

        // تحريك الأعلام باستمرار (محاكاة تموج القماش مع الرياح)
        let windTime = 0;
        setInterval(function () {
          windTime += 0.12;
          animatedFlags.forEach(function (item) {
            const posAttr = item.mesh.geometry.attributes.position;
            for (let i = 0; i < posAttr.count; i++) {
              const vx = posAttr.getX(i);
              const vy = posAttr.getY(i);
              const waveZ = Math.sin(vx * 4.5 - windTime + item.phase) * (vx * 0.16)
                          + Math.cos(vy * 3.0 - windTime * 0.8) * (vx * 0.04);
              posAttr.setZ(i, waveZ);
            }
            posAttr.needsUpdate = true;
            item.mesh.geometry.computeVertexNormals();
          });
        }, 25);
      })();

      // =========================================================
      // 5. بناء الجدران الداخلية للغرف
      // =========================================================
      const wallSealMat = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.5 });

      function addRoomWall(w, h, d, x, z) {
        const wall = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), wallSealMat);
        wall.position.set(x, h / 2, z);
        wall.castShadow = true;
        wall.receiveShadow = true;
        scene.add(wall);
        makeWallSolid(wall, false);
      }

      const wallH = 4.2;
      addRoomWall(27.6, wallH, 0.35, 5.0, -15.5);
      addRoomWall(0.35, wallH, 22.6, -8.5, -4.5);
      addRoomWall(0.35, wallH, 22.6, 18.5, -4.5);
      addRoomWall(6.5, wallH, 0.35, -5.0, -5);
      addRoomWall(7.5, wallH, 0.35, 5.5, -5);
      addRoomWall(5.5, wallH, 0.35, 15.5, -5);
      addRoomWall(0.35, wallH, 10.5, 5.5, -10.2);

      // =========================================================
      // 5.5 إغلاق فجوات الجدران وبناء أسقف عصرية مضيئة (LED Ceilings)
      // =========================================================
      function buildModernCeilingsAndSealGaps(buildingWidth, buildingDepth, wallHeight, centerX, centerZ) {
        const ceilingSystem = new THREE.Group();
        scene.add(ceilingSystem);

        const mainCeilingMat = new THREE.MeshStandardMaterial({
          color: 0xf1f5f9,
          roughness: 0.6,
          metalness: 0.05
        });

        const recessCeilingMat = new THREE.MeshStandardMaterial({
          color: 0xcbd5e1,
          roughness: 0.5
        });

        const ledGlowMat = new THREE.MeshStandardMaterial({
          color: 0xffffff,
          emissive: 0xbae6fd,
          emissiveIntensity: 2.2
        });

        const warmLedMat = new THREE.MeshStandardMaterial({
          color: 0xffedd5,
          emissive: 0xfdba74,
          emissiveIntensity: 1.8
        });

        const wallSealMat = new THREE.MeshStandardMaterial({
          color: 0xe2e8f0,
          roughness: 0.5
        });

        function addSealingWall(w, h, d, x, z) {
          const wall = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), wallSealMat);
          wall.position.set(x, h / 2, z);
          wall.castShadow = true;
          wall.receiveShadow = true;
          ceilingSystem.add(wall);
          makeWallSolid(wall, false);
        }

        // إغلاق الجدران المحيطية الخارجية للغرف بالكامل لضمان عدم ظهور السماء من أي زاوية
        const halfW = buildingWidth / 2;
        const minZ = centerZ - buildingDepth / 2;

        addSealingWall(buildingWidth + 0.6, wallHeight, 0.35, centerX, minZ);
        addSealingWall(0.35, wallHeight, buildingDepth + 0.6, centerX - halfW, centerZ);
        addSealingWall(0.35, wallHeight, buildingDepth + 0.6, centerX + halfW, centerZ);

        // سد الزوايا والأعمدة الفاصلة حول أبواب الغرف والمدخل دون إغلاق الممرات
        addSealingWall(1.0, wallHeight, 0.4, -2.0, -5);
        addSealingWall(1.0, wallHeight, 0.4, 2.0, -5);
        addSealingWall(1.0, wallHeight, 0.4, 9.0, -5);
        addSealingWall(1.0, wallHeight, 0.4, 13.0, -5);
        addSealingWall(11.1, wallHeight, 0.35, -3.0, 6.8);
        addSealingWall(12.5, wallHeight, 0.35, 12.3, 6.8);

        // بناء السقف الرئيسي الكامل لتغطية المبنى والغرف
        const roofSlab = new THREE.Mesh(
          new THREE.BoxGeometry(buildingWidth + 0.8, 0.35, buildingDepth + 0.8),
          mainCeilingMat
        );
        roofSlab.position.set(centerX, wallHeight + 0.15, centerZ);
        roofSlab.receiveShadow = true;
        ceilingSystem.add(roofSlab);

        // ديكور الأسقف المعلقة وإضاءة LED لكل غرفة ومنطقة
        function createRoomCeilingDecor(roomX, roomZ, width, depth, withPointLight) {
          const decorGroup = new THREE.Group();
          decorGroup.position.set(roomX, wallHeight - 0.05, roomZ);

          const panel = new THREE.Mesh(new THREE.BoxGeometry(width - 0.8, 0.12, depth - 0.8), recessCeilingMat);
          decorGroup.add(panel);

          const stripThick = 0.12;
          const frontStrip = new THREE.Mesh(new THREE.BoxGeometry(width - 0.7, 0.06, stripThick), warmLedMat);
          frontStrip.position.set(0, -0.04, (depth - 0.8) / 2);
          decorGroup.add(frontStrip);

          const backStrip = new THREE.Mesh(new THREE.BoxGeometry(width - 0.7, 0.06, stripThick), warmLedMat);
          backStrip.position.set(0, -0.04, -(depth - 0.8) / 2);
          decorGroup.add(backStrip);

          const leftStrip = new THREE.Mesh(new THREE.BoxGeometry(stripThick, 0.06, depth - 0.7), warmLedMat);
          leftStrip.position.set(-(width - 0.8) / 2, -0.04, 0);
          decorGroup.add(leftStrip);

          const rightStrip = new THREE.Mesh(new THREE.BoxGeometry(stripThick, 0.06, depth - 0.7), warmLedMat);
          rightStrip.position.set((width - 0.8) / 2, -0.04, 0);
          decorGroup.add(rightStrip);

          const lightBarGeo = new THREE.BoxGeometry(0.25, 0.05, depth * 0.55);
          const bar1 = new THREE.Mesh(lightBarGeo, ledGlowMat);
          bar1.position.set(-width * 0.18, -0.07, 0);
          decorGroup.add(bar1);

          const bar2 = new THREE.Mesh(lightBarGeo, ledGlowMat);
          bar2.position.set(width * 0.18, -0.07, 0);
          decorGroup.add(bar2);

          if (withPointLight) {
            const roomLight = new THREE.PointLight(0xe0f2fe, 0.85, 16);
            roomLight.position.set(0, -0.4, 0);
            decorGroup.add(roomLight);
          }

          ceilingSystem.add(decorGroup);
        }

        // توزيع ديكور الأسقف المضيئة على غرفتي X-Ray و CT وصالة الانتظار
        createRoomCeilingDecor(-1.5, -10.2, 12.5, 9.2, true);
        createRoomCeilingDecor(12.0, -10.2, 12.0, 9.2, true);
        createRoomCeilingDecor(-1.5, 1.0, 12.5, 10.5, true);
        createRoomCeilingDecor(12.0, 1.0, 12.0, 10.5, false);

        return ceilingSystem;
      }

      buildModernCeilingsAndSealGaps(27.0, 22.3, 4.2, 5.0, -4.35);

      // =========================================================
      // 6. الأجهزة الطبية داخل الغرف (X-Ray, CT, صالة الانتظار)
      // =========================================================
      const blackBodyMat = new THREE.MeshStandardMaterial({ color: 0x111318, roughness: 0.3, metalness: 0.4 });
      const glossyBlackMat = new THREE.MeshStandardMaterial({ color: 0x090a0d, roughness: 0.15, metalness: 0.85 });
      const darkChromeMat = new THREE.MeshStandardMaterial({ color: 0x64748b, roughness: 0.2, metalness: 0.9 });
      const tablePadMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.6 });
      const laserRedMat = new THREE.MeshBasicMaterial({ color: 0xff1e1e, transparent: true, opacity: 0.85 });
      const collimatorLightMat = new THREE.MeshBasicMaterial({ color: 0xfef08a, transparent: true, opacity: 0.35, side: THREE.DoubleSide });

      const xraySim = {
        group: new THREE.Group(),
        tableTop: null,
        tubeArm: null,
        tubeHead: null,
        wallBucky: null,
        collimatorBeam: null,
        patient: null,
        isLightOn: false,
        standDir: 1
      };

      function createPatientMesh() {
        const p = new THREE.Group();
        const gownMat = new THREE.MeshStandardMaterial({ color: 0x0284c7, roughness: 0.7 });
        const skinMat = new THREE.MeshStandardMaterial({ color: 0xe2a76f, roughness: 0.5 });

        const torso = new THREE.Mesh(new THREE.CylinderGeometry(0.21, 0.19, 0.95, 16), gownMat);
        torso.position.y = 0.15;

        const legs = new THREE.Mesh(new THREE.CylinderGeometry(0.17, 0.14, 0.75, 16), gownMat);
        legs.position.y = -0.65;

        const head = new THREE.Mesh(new THREE.SphereGeometry(0.16, 16, 16), skinMat);
        head.position.y = 0.82;

        const armR = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.04, 0.65, 12), skinMat);
        armR.position.set(0.26, 0.15, 0);

        const armL = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.04, 0.65, 12), skinMat);
        armL.position.set(-0.26, 0.15, 0);

        p.add(torso, legs, head, armR, armL);
        return p;
      }

      function initBlackXRay(x, z) {
        xraySim.group.position.set(x, 0, z);
        scene.add(xraySim.group);

        const tableBase = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.75, 0.7), blackBodyMat);
        tableBase.position.set(0, 0.375, 0);
        tableBase.castShadow = true;
        xraySim.group.add(tableBase);
        makeWallSolid(tableBase, false);

        xraySim.tableTop = new THREE.Group();
        xraySim.tableTop.position.set(0, 0.8, 0);
        const topBoard = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.08, 0.85), glossyBlackMat);
        const mattress = new THREE.Mesh(new THREE.BoxGeometry(2.3, 0.05, 0.78), tablePadMat);
        mattress.position.y = 0.06;
        xraySim.tableTop.add(topBoard, mattress);
        xraySim.group.add(xraySim.tableTop);

        const rail = new THREE.Mesh(new THREE.BoxGeometry(3.4, 0.1, 0.25), darkChromeMat);
        rail.position.set(0.3, 3.8, 0);
        xraySim.group.add(rail);

        xraySim.tubeArm = new THREE.Group();
        xraySim.tubeArm.position.set(0, 2.2, 0);
        const col = new THREE.Mesh(new THREE.CylinderGeometry(0.07, 0.07, 1.7, 16), darkChromeMat);
        col.position.y = 0.8;
        xraySim.tubeArm.add(col);

        xraySim.tubeHead = new THREE.Group();
        const housing = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.35, 0.35), glossyBlackMat);
        const collimator = new THREE.Mesh(new THREE.BoxGeometry(0.25, 0.22, 0.25), blackBodyMat);
        collimator.position.y = -0.25;

        const beamGeo = new THREE.ConeGeometry(0.45, 1.4, 4, 1, true);
        beamGeo.rotateY(Math.PI / 4);
        xraySim.collimatorBeam = new THREE.Mesh(beamGeo, collimatorLightMat);
        xraySim.collimatorBeam.position.y = -0.95;
        xraySim.collimatorBeam.visible = false;

        xraySim.tubeHead.add(housing, collimator, xraySim.collimatorBeam);
        xraySim.tubeArm.add(xraySim.tubeHead);
        xraySim.group.add(xraySim.tubeArm);

        const standPole = new THREE.Mesh(new THREE.BoxGeometry(0.14, 2.6, 0.14), darkChromeMat);
        standPole.position.set(2.2, 1.3, 0);
        xraySim.group.add(standPole);

        xraySim.wallBucky = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.65, 0.65), glossyBlackMat);
        xraySim.wallBucky.position.set(2.08, 1.4, 0);
        xraySim.group.add(xraySim.wallBucky);

        xraySim.patient = createPatientMesh();
        xraySim.patient.position.set(0, 0.25, 0);
        xraySim.patient.rotation.z = Math.PI / 2;
        xraySim.patient.visible = false;
        xraySim.tableTop.add(xraySim.patient);
      }

      const ctSim = {
        group: new THREE.Group(),
        gantry: null,
        innerRing: null,
        couch: null,
        laserPlane: null,
        patient: null,
        isScanning: false,
        isLaserOn: false
      };

      function initBlackCT(x, z) {
        ctSim.group.position.set(x, 0, z);
        scene.add(ctSim.group);

        const base = new THREE.Mesh(new THREE.BoxGeometry(2.2, 0.4, 1.1), blackBodyMat);
        base.position.set(0, 0.2, -1.2);
        base.castShadow = true;
        ctSim.group.add(base);
        makeWallSolid(base, false);

        ctSim.gantry = new THREE.Group();
        ctSim.gantry.position.set(0, 1.45, -1.2);

        const outerTorus = new THREE.Mesh(new THREE.TorusGeometry(1.15, 0.38, 24, 48), glossyBlackMat);
        outerTorus.castShadow = true;
        ctSim.gantry.add(outerTorus);

        ctSim.innerRing = new THREE.Mesh(new THREE.TorusGeometry(0.82, 0.06, 16, 36), darkChromeMat);
        ctSim.gantry.add(ctSim.innerRing);

        const laserGeo = new THREE.RingGeometry(0.01, 0.78, 32);
        ctSim.laserPlane = new THREE.Mesh(laserGeo, laserRedMat);
        ctSim.laserPlane.visible = false;
        ctSim.gantry.add(ctSim.laserPlane);

        ctSim.group.add(ctSim.gantry);

        const couchBase = new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.85, 2.2), blackBodyMat);
        couchBase.position.set(0, 0.425, 1.1);
        couchBase.castShadow = true;
        ctSim.group.add(couchBase);
        makeWallSolid(couchBase, false);

        ctSim.couch = new THREE.Group();
        ctSim.couch.position.set(0, 0.9, 1.1);
        const couchBed = new THREE.Mesh(new THREE.BoxGeometry(0.68, 0.08, 2.8), glossyBlackMat);
        ctSim.couch.add(couchBed);

        ctSim.patient = createPatientMesh();
        ctSim.patient.position.set(0, 0.22, 0.1);
        ctSim.patient.rotation.x = -Math.PI / 2;
        ctSim.patient.visible = false;
        ctSim.couch.add(ctSim.patient);

        ctSim.group.add(ctSim.couch);
      }

      // تشغيل بناء جهازي X-Ray و CT في غرفتيهما
      initBlackXRay(0, -10.5);
      initBlackCT(11, -10.5);

      // لوحة التحكم الطبية الشاملة للأقسام الخمسة (54 وضعية)
      const uiContainer = document.createElement('div');
      uiContainer.innerHTML = `
        <button id="btn-open-protocols" type="button" style="position:fixed; top:62px; left:14px; background:rgba(15, 23, 42, 0.82); backdrop-filter:blur(8px); -webkit-backdrop-filter:blur(8px); color:#fff; border:1px solid rgba(56, 189, 248, 0.6); border-radius:20px; padding:6px 12px; font-weight:bold; font-size:11.5px; z-index:40; cursor:pointer; box-shadow:0 4px 12px rgba(0,0,0,0.35); touch-action:manipulation;">
          🎛️ الأجهزة والوضعيات (54 وضعية)
        </button>

        <div id="panel-protocols" style="display:none; position:fixed; bottom:140px; left:auto; right:14px; transform:none; background:rgba(10, 15, 28, 0.72); backdrop-filter:blur(12px); -webkit-backdrop-filter:blur(12px); border:1px solid rgba(56, 189, 248, 0.45); border-radius:14px; padding:8px 10px; color:#fff; z-index:45; width:280px; max-width:82vw; max-height:52vh; overflow-y:auto; font-size:11px; direction:rtl; box-shadow:0 8px 24px rgba(0,0,0,0.45); transition:all 0.25s ease;">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px; border-bottom:1px solid rgba(30, 41, 59, 0.8); padding-bottom:5px;">
            <strong style="color:#38bdf8; font-size:12px;">موسوعة الوضعيات السريرية (54 وضعية)</strong>
            <button id="btn-close-protocols" type="button" style="background:#ef4444; color:#fff; border:none; border-radius:6px; padding:2px 8px; font-size:10px; cursor:pointer;">إغلاق</button>
          </div>

          <div style="display:grid; grid-template-columns:1fr; gap:4px; margin-bottom:6px;">
            <div>
              <label style="color:#94a3b8; font-size:10px;">1. القسم التشريحي (5 أقسام):</label>
              <select id="select-region" style="width:100%; padding:4px 6px; margin-top:2px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #38bdf8; border-radius:6px; font-size:10.5px;">
                <option value="upper">1. الأطراف العلوية (Upper Extremities - 12)</option>
                <option value="lower">2. الأطراف السفلية والحوض (Lower & Pelvis - 12)</option>
                <option value="chest" selected>3. الصدر والبطن (Chest & Abdomen - 10)</option>
                <option value="spine">4. العمود الفقري (Spine - 10)</option>
                <option value="skull">5. الرأس والوجه (Skull & Facial - 10)</option>
              </select>
            </div>
            <div>
              <label style="color:#94a3b8; font-size:10px;">2. اختر الوضعية / شكوى المريض:</label>
              <select id="select-sub-protocol" style="width:100%; padding:4px 6px; margin-top:2px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #eab308; border-radius:6px; font-size:10.5px;"></select>
            </div>
          </div>

          <div id="ctrl-xray-box" style="display:grid; grid-template-columns:repeat(3, 1fr); gap:4px;">
            <button type="button" data-cmd="tubeLeft" style="padding:5px 4px; font-size:10.5px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #475569; border-radius:6px; cursor:pointer;">تيوب يسار ◀</button>
            <button type="button" data-cmd="tubeRight" style="padding:5px 4px; font-size:10.5px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #475569; border-radius:6px; cursor:pointer;">تيوب يمين ▶</button>
            <button type="button" data-cmd="tubeTilt" style="padding:5px 4px; font-size:10.5px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #475569; border-radius:6px; cursor:pointer;">تدوير التيوب 🔄</button>
            <button type="button" data-cmd="tableLeft" style="padding:5px 4px; font-size:10.5px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #475569; border-radius:6px; cursor:pointer;">طاولة يسار ◀</button>
            <button type="button" data-cmd="tableRight" style="padding:5px 4px; font-size:10.5px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #475569; border-radius:6px; cursor:pointer;">طاولة يمين ▶</button>
            <button type="button" data-cmd="standMove" style="padding:5px 4px; font-size:10.5px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #475569; border-radius:6px; cursor:pointer;">ستاند أعلى/أسفل ↕</button>
            <button type="button" data-cmd="xrayLight" style="padding:5px 4px; font-size:10.5px; background:#ca8a04; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">ضوء السنتر 💡</button>
            <button type="button" data-cmd="xrayExpose" style="grid-column:span 2; padding:5px 4px; font-size:10.5px; background:#16a34a; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">⚡ إطلاق الأشعة (EXPOSE)</button>
          </div>

          <div id="ctrl-ct-box" style="display:none; grid-template-columns:repeat(3, 1fr); gap:4px;">
            <button type="button" data-cmd="ctIn" style="padding:5px 4px; font-size:10.5px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #475569; border-radius:6px; cursor:pointer;">إدخال الطاولة ▲</button>
            <button type="button" data-cmd="ctOut" style="padding:5px 4px; font-size:10.5px; background:rgba(30, 41, 59, 0.85); color:#fff; border:1px solid #475569; border-radius:6px; cursor:pointer;">إخراج الطاولة ▼</button>
            <button type="button" data-cmd="ctLaser" style="padding:5px 4px; font-size:10.5px; background:#dc2626; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">ليزر السنتر 🔴</button>
            <button type="button" data-cmd="ctScan" style="grid-column:span 3; padding:6px 4px; font-size:10.5px; background:#0284c7; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">🌀 بدء المسح المقطعي (START CT SCAN)</button>
          </div>

          <div id="sim-status-msg" style="margin-top:6px; text-align:center; color:#7dd3fc; font-weight:bold; font-size:10.5px;">الحالة جاهزة للتصوير</div>
        </div>
      `;
      document.body.appendChild(uiContainer);

      const devicePanel = document.getElementById('panel-protocols');
      const xrayBtns = document.getElementById('ctrl-xray-box');
      const ctBtns = document.getElementById('ctrl-ct-box');
      const statusMsg = document.getElementById('sim-status-msg');
      const regionSelect = document.getElementById('select-region');
      const subProtocolSelect = document.getElementById('select-sub-protocol');

      // قاعدة البيانات المضغوطة للـ 54 وضعية: [الاسم, النوع ('x'|'c'), الوضعية/الإزاحة, إزاحة/إمالة, السنتر]
      const DB = {
        upper: [
          ['1. X-Ray: الأصابع (Fingers PA/Obl/Lat)', 'x', 't', -0.45, 'السنتر: المفصل السلامي الداني (PIP Joint)'],
          ['2. X-Ray: الإبهام (Thumb AP/PA/Lat)', 'x', 't', -0.42, 'السنتر: المفصل المشطي السلامي الأول (1st MCP)'],
          ['3. X-Ray: اليد كاملة (Hand PA/Oblique)', 'x', 't', -0.38, 'السنتر: المفصل المشطي السلامي الثالث (3rd MCP)'],
          ['4. X-Ray: الرسغ (Wrist PA/Obl/Lat)', 'x', 't', -0.34, 'السنتر: منتصف عظام الرسغ (Mid-carpal)'],
          ['5. X-Ray: العظم الزورقي (Scaphoid 15°)', 'x', 't', -0.34, 'السنتر: العظم الزورقي مع انحراف زندي وزاوية 15°'],
          ['6. X-Ray: الساعد (Forearm AP/Lat)', 'x', 't', -0.28, 'السنتر: منتصف الساعد مع شمول الرسغ والمرفق'],
          ['7. X-Ray: المرفق (Elbow AP/Lat 90°)', 'x', 't', -0.22, 'السنتر: منتصف مفصل المرفق (Mid-elbow joint)'],
          ['8. X-Ray: العضد (Humerus AP/Lat)', 'x', 's', 1.45, 'السنتر: منتصف عظم العضد على الستاند'],
          ['9. X-Ray: الكتف (Shoulder AP Int/Ext)', 'x', 's', 1.55, 'السنتر: 1 إنش أسفل الناتئ الغرابي (Coracoid)'],
          ['10. X-Ray: الكتف المحوري (Scapular Y-View)', 'x', 's', 1.55, 'السنتر: المفصل الحقاني العضدي مع تدوير 45°-60°'],
          ['11. X-Ray: الترقوة والمفصل الأخرمي (Clavicle/AC)', 'x', 's', 1.6, 'السنتر: منتصف الترقوة مع زاوية رأسية 15°'],
          ['12. CT: مقطعية الطرف العلوي (CT Upper 3D)', 'c', -0.2, 0, 'CT: توجيه الليزر على المفصل المصاب']
        ],
        lower: [
          ['1. X-Ray: أصابع القدم (Toes AP/Obl)', 'x', 't', 0.85, 'السنتر: المفصل المشطي السلامي (MTP Joint)'],
          ['2. X-Ray: القدم كاملة (Foot AP/Obl/Lat)', 'x', 't', 0.8, 'السنتر: قاعدة المشط الثالث للقدم'],
          ['3. X-Ray: عظم الكعب (Calcaneus Axial/Lat)', 'x', 't', 0.78, 'السنتر: قاعدة المشط الثالث بزاوية 40°'],
          ['4. X-Ray: الكاحل (Ankle AP/Mortise/Lat)', 'x', 't', 0.72, 'السنتر: منتصف المسافة بين الكعبين (15° Mortise)'],
          ['5. X-Ray: الساق (Tibia & Fibula AP/Lat)', 'x', 't', 0.62, 'السنتر: منتصف الساق مع شمول الكاحل والركبة'],
          ['6. X-Ray: الركبة (Knee AP/Lat/Obl)', 'x', 't', 0.52, 'السنتر: نصف إنش أسفل قمة الرضفة (Patella)'],
          ['7. X-Ray: الرضفة (Patella Skyline)', 'x', 't', 0.52, 'السنتر: المفصل الرضفي الفخذي بثني 45°'],
          ['8. X-Ray: عظم الفخذ (Femur AP/Lat)', 'x', 't', 0.35, 'السنتر: منتصف عظم الفخذ (Mid-femur)'],
          ['9. X-Ray: مفصل الورك (Hip AP & Frog-Leg)', 'x', 't', 0.2, 'السنتر: عنق الفخذ (1-2 إنش أسفل الرباط الإربي)'],
          ['10. X-Ray: عظام الحوض (Pelvis AP)', 'x', 't', 0.15, 'السنتر: منتصف المسافة بين ASIS والارتفاق العاني'],
          ['11. X-Ray: المفصل العجزي الحرقفي (SI Joints)', 'x', 't', 0.12, 'السنتر: 2 إنش أسفل ASIS بزاوية 30° للأعلى'],
          ['12. CT: مقطعية الحوض والورك والركبة (CT Pelvis)', 'c', -0.45, 0, 'CT: خط الليزر عند العرف الحرقفي (Iliac Crest)']
        ],
        chest: [
          ['1. X-Ray: الصدر الخلفي الأمامي (Chest PA)', 'x', 's', 1.45, 'السنتر: الفقرة الصدرية T7 مع شهيق عميق'],
          ['2. X-Ray: الصدر الجانبي (Chest Lateral)', 'x', 's', 1.45, 'السنتر: منتصف الإبط عند مستوى T7'],
          ['3. X-Ray: الصدر مستلقياً (Chest AP Supine)', 'x', 't', -0.15, 'السنتر: 3 إنش أسفل الثلمة الوداجية'],
          ['4. X-Ray: قمة الرئة (Chest Apical Lordotic)', 'x', 's', 1.5, 'السنتر: منتصف القص بزاوية 15°-20° للأعلى'],
          ['5. X-Ray: الأضلاع والقص (Ribs & Sternum)', 'x', 's', 1.45, 'السنتر: T7 للأضلاع العلوية أو T10 للسفلية'],
          ['6. X-Ray: البطن مستلقياً (Abdomen AP Supine)', 'x', 't', 0.05, 'السنتر: مستوى العرف الحرقفي (Iliac Crest)'],
          ['7. X-Ray: البطن واقفاً (Abdomen Erect)', 'x', 's', 1.25, 'السنتر: 2 إنش فوق العرف الحرقفي لإظهار الحجاب الحاجز'],
          ['8. CT: مقطعية الصدر (CT Chest / HRCT)', 'c', -0.1, 0, 'CT: خط الليزر عند الثلمة الوداجية'],
          ['9. CT: مقطعية البطن والحوض (CT Abd & Pelvis)', 'c', -0.35, 0, 'CT: من أعلى الحجاب الحاجز حتى الارتفاق العاني'],
          ['10. CT: حصوات الكلى (CT KUB Non-Contrast)', 'c', -0.3, 0, 'CT: السنتر عند الناتئ الرهابي (Xiphoid)']
        ],
        spine: [
          ['1. X-Ray: الفقرات العنقية (C-Spine AP/Lat)', 'x', 's', 1.75, 'السنتر: الفقرة C4 (الغضروف الدرقي)'],
          ['2. X-Ray: فم مفتوح (C-Spine Open Mouth C1-C2)', 'x', 's', 1.78, 'السنتر: منتصف الفم المفتوح للأطلس والمحور'],
          ['3. X-Ray: العنقية المائلة (C-Spine Oblique 45°)', 'x', 's', 1.75, 'السنتر: C4 مع تدوير 45° للثقوب الفقرية'],
          ['4. X-Ray: وضعية السباح (Swimmer’s C7-T1)', 'x', 's', 1.65, 'السنتر: مستوى T1 مع رفع ذراع وخفض الآخر'],
          ['5. X-Ray: الفقرات الصدرية (T-Spine AP/Lat)', 'x', 't', -0.1, 'السنتر: الفقرة الصدرية T7'],
          ['6. X-Ray: الفقرات القطنية (L-Spine AP/Lat)', 'x', 't', 0.1, 'السنتر: مستوى العرف الحرقفي (L4-L5)'],
          ['7. X-Ray: القطنية المائلة (Lumbar Oblique)', 'x', 't', 0.1, 'السنتر: L3 بتدوير 45° (Scottie Dog)'],
          ['8. X-Ray: مفصل L5-S1 والعجز (Sacrum & Coccyx)', 'x', 't', 0.15, 'السنتر: 1.5 إنش أسفل العرف الحرقفي بزاوية 30°'],
          ['9. X-Ray: العمود الفقري الكامل (Scoliosis)', 'x', 's', 1.4, 'السنتر: منتصف الكاسيت الطويل على مسافة 180 سم'],
          ['10. CT: مقطعية العمود الفقري (CT Spine)', 'c', -0.25, 0.15, 'CT: إمالة الحلقة لتوازي الأقراص الغضروفية']
        ],
        skull: [
          ['1. X-Ray: الجمجمة (Skull PA / Towne 30°)', 'x', 's', 1.85, 'السنتر: المقطب (Glabella) أو 2.5 إنش أعلاه في Towne'],
          ['2. X-Ray: الجمجمة الجانبية (Skull Lateral)', 'x', 's', 1.85, 'السنتر: 2 إنش فوق الصماخ السمعي (EAM)'],
          ['3. X-Ray: الجيوب الأنفية (Sinuses Waters/Caldwell)', 'x', 's', 1.82, 'السنتر: خروج الأشعة من الشوكة الأنفية (Acanthion)'],
          ['4. X-Ray: عظام الأنف (Nasal Bones Lateral)', 'x', 's', 1.83, 'السنتر: نصف إنش أسفل جسر الأنف (Nasion)'],
          ['5. X-Ray: عظام الوجه والحجاج (Facial & Orbits)', 'x', 's', 1.82, 'السنتر: الشوكة الأنفية (Acanthion)'],
          ['6. X-Ray: الفك السفلي (Mandible PA/Axiolateral)', 'x', 's', 1.8, 'السنتر: التقاء الشفتين أو جسم الفك بزاوية 25°'],
          ['7. X-Ray: المفصل الفكي الصدغي (TMJ Open/Close)', 'x', 's', 1.84, 'السنتر: نصف إنش أمام و2 إنش فوق الصماخ السمعي'],
          ['8. CT: مقطعية الدماغ (CT Brain)', 'c', 0.15, 0.2, 'CT: خط الليزر موازٍ للخط الحجاجي الصماخي (OML)'],
          ['9. CT: مقطعية الجيوب (CT Sinuses Coronal)', 'c', 0.15, 0, 'CT: مقاطع رقيقة 1 ملم للجيوب الأنفية'],
          ['10. CT: مقطعية الوجه والأذن (CT Facial/Temporal)', 'c', 0.15, 0, 'CT: دقة عظمية عالية وإعادة بناء 3D']
        ]
      };

      document.getElementById('btn-open-protocols').addEventListener('click', function () {
        devicePanel.style.display = devicePanel.style.display === 'none' ? 'block' : 'none';
      });

      document.getElementById('btn-close-protocols').addEventListener('click', function () {
        devicePanel.style.display = 'none';
      });

      function applySelectedProtocol(row) {
        if (!row) return;
        const isCT = row[1] === 'c';
        xrayBtns.style.display = isCT ? 'none' : 'grid';
        ctBtns.style.display = isCT ? 'grid' : 'none';

        if (!isCT) {
          const mode = row[2]; // 's' = Stand, 't' = Table
          const val = row[3];
          ctSim.gantry.rotation.x = 0;
          if (mode === 's') {
            if (xraySim.patient.parent) xraySim.patient.parent.remove(xraySim.patient);
            xraySim.group.add(xraySim.patient);
            xraySim.patient.position.set(1.85, 1.05, 0);
            xraySim.patient.rotation.set(0, Math.PI / 2, 0);
            xraySim.wallBucky.position.y = val || 1.45;
          } else {
            if (xraySim.patient.parent) xraySim.patient.parent.remove(xraySim.patient);
            xraySim.tableTop.add(xraySim.patient);
            xraySim.patient.position.set(val || 0, 0.25, 0);
            xraySim.patient.rotation.set(0, 0, Math.PI / 2);
            xraySim.tubeArm.position.x = 0;
            xraySim.tubeHead.rotation.z = 0;
          }
        } else {
          const couchZ = row[2];
          const gantryTilt = row[3] || 0;
          ctSim.couch.position.z = couchZ !== undefined ? couchZ : 0.1;
          ctSim.gantry.rotation.x = gantryTilt;
          ctSim.isLaserOn = true;
          ctSim.laserPlane.visible = true;
        }
        statusMsg.textContent = row[4];
      }

      function populateSubProtocols(regionKey) {
        const list = DB[regionKey] || [];
        subProtocolSelect.innerHTML = '';
        list.forEach(function (item, idx) {
          const opt = document.createElement('option');
          opt.value = String(idx);
          opt.textContent = item[0];
          subProtocolSelect.appendChild(opt);
        });
        if (list.length > 0) applySelectedProtocol(list[0]);
      }

      regionSelect.addEventListener('change', function () {
        populateSubProtocols(this.value);
      });

      subProtocolSelect.addEventListener('change', function () {
        const list = DB[regionSelect.value] || [];
        const idx = parseInt(subProtocolSelect.value, 10) || 0;
        applySelectedProtocol(list[idx]);
      });

      populateSubProtocols(regionSelect.value);

      devicePanel.addEventListener('click', function (e) {
        const act = e.target.getAttribute('data-cmd');
        if (!act) return;

        if (act === 'tubeLeft') xraySim.tubeArm.position.x = Math.max(-1.0, xraySim.tubeArm.position.x - 0.2);
        if (act === 'tubeRight') xraySim.tubeArm.position.x = Math.min(1.3, xraySim.tubeArm.position.x + 0.2);
        if (act === 'tubeTilt') xraySim.tubeHead.rotation.z = xraySim.tubeHead.rotation.z === 0 ? Math.PI / 2 : 0;
        if (act === 'tableLeft') xraySim.tableTop.position.x = Math.max(-0.5, xraySim.tableTop.position.x - 0.15);
        if (act === 'tableRight') xraySim.tableTop.position.x = Math.min(0.5, xraySim.tableTop.position.x + 0.15);
        if (act === 'standMove') {
          xraySim.wallBucky.position.y += 0.25 * xraySim.standDir;
          if (xraySim.wallBucky.position.y > 1.9 || xraySim.wallBucky.position.y < 0.9) xraySim.standDir *= -1;
        }
        if (act === 'xrayLight') {
          xraySim.isLightOn = !xraySim.isLightOn;
          xraySim.collimatorBeam.visible = xraySim.isLightOn;
          statusMsg.textContent = xraySim.isLightOn ? '💡 ضوء السنتر مفعّل' : 'تم إطفاء ضوء السنتر';
        }
        if (act === 'xrayExpose') {
          xraySim.collimatorBeam.visible = true;
          xrayRoomLight.intensity = 2.6;
          statusMsg.textContent = '⚡ تم التقاط صورة الأشعة بنجاح!';
          setTimeout(function () {
            xrayRoomLight.intensity = 1.0;
            xraySim.collimatorBeam.visible = xraySim.isLightOn;
          }, 320);
        }
        if (act === 'ctIn') ctSim.couch.position.z = Math.max(-0.6, ctSim.couch.position.z - 0.25);
        if (act === 'ctOut') ctSim.couch.position.z = Math.min(1.2, ctSim.couch.position.z + 0.25);
        if (act === 'ctLaser') {
          ctSim.isLaserOn = !ctSim.isLaserOn;
          ctSim.laserPlane.visible = ctSim.isLaserOn;
          statusMsg.textContent = ctSim.isLaserOn ? '🔴 ليزر السنتر مفعّل' : 'تم إطفاء ليزر السنتر';
        }
        if (act === 'ctScan') {
          ctSim.isScanning = !ctSim.isScanning;
          statusMsg.textContent = ctSim.isScanning ? '🌀 جاري المسح المقطعي ودوران الحلقة...' : 'تم إيقاف المسح المقطعي';
        }
      });

      // =========================================================
      // 6.5 نافذة شاشة عرض الأشعة الطبية المدمجة (DICOM Viewer)
      // =========================================================
      const dicomViewerBox = document.createElement('div');
      dicomViewerBox.id = 'dicom-result-viewer';
      Object.assign(dicomViewerBox.style, {
        display: 'none',
        position: 'fixed',
        top: '110px',
        left: '14px',
        width: '235px',
        background: 'rgba(6, 10, 18, 0.92)',
        border: '1px solid #38bdf8',
        borderRadius: '12px',
        padding: '8px',
        color: '#f8fafc',
        zIndex: '46',
        direction: 'rtl',
        backdropFilter: 'blur(10px)',
        webkitBackdropFilter: 'blur(10px)',
        boxShadow: '0 8px 25px rgba(0, 0, 0, 0.75)',
        fontFamily: 'Tahoma, Arial, sans-serif'
      });

      dicomViewerBox.innerHTML = `
        <div style="display:flex; justify-content:space-between; align-items:center; border-bottom:1px solid #1e293b; padding-bottom:4px; margin-bottom:6px;">
          <span style="color:#38bdf8; font-weight:bold; font-size:11px;">🖥️ شاشة العرض (DICOM)</span>
          <button id="close-dicom-btn" type="button" style="background:#ef4444; color:#fff; border:none; border-radius:4px; padding:1px 6px; font-size:10px; cursor:pointer;">✕</button>
        </div>
        <canvas id="dicom-canvas" width="220" height="220" style="width:100%; height:190px; background:#000; border-radius:6px; border:1px solid #334155; display:block;"></canvas>
        <div id="dicom-meta-info" style="margin-top:5px; font-size:10px; color:#94a3b8; line-height:1.4;"></div>
      `;
      document.body.appendChild(dicomViewerBox);

      document.getElementById('close-dicom-btn').addEventListener('click', function () {
        dicomViewerBox.style.display = 'none';
      });

      function renderMedicalScan(regionKey, protocolTitle, isCT) {
        const dicomCanvas = document.getElementById('dicom-canvas');
        const ctx = dicomCanvas.getContext('2d');
        const meta = document.getElementById('dicom-meta-info');

        ctx.fillStyle = '#020408';
        ctx.fillRect(0, 0, 220, 220);

        ctx.strokeStyle = 'rgba(226, 232, 240, 0.85)';
        ctx.fillStyle = 'rgba(203, 213, 225, 0.25)';
        ctx.shadowColor = '#ffffff';
        ctx.shadowBlur = 8;

        ctx.save();
        ctx.translate(110, 110);

        if (isCT) {
          ctx.beginPath();
          ctx.ellipse(0, 0, 75, 65, 0, 0, Math.PI * 2);
          ctx.lineWidth = 5;
          ctx.stroke();
          ctx.fill();

          if (regionKey === 'skull') {
            ctx.beginPath();
            ctx.ellipse(-15, -5, 10, 22, -0.2, 0, Math.PI * 2);
            ctx.ellipse(15, -5, 10, 22, 0.2, 0, Math.PI * 2);
            ctx.fillStyle = '#050811';
            ctx.fill();
          } else {
            ctx.beginPath();
            ctx.arc(0, 42, 12, 0, Math.PI * 2);
            ctx.fillStyle = '#ffffff';
            ctx.fill();
          }
        } else {
          ctx.lineWidth = 3;
          if (regionKey === 'chest' || regionKey === 'chest_abd') {
            for (let i = -3; i <= 3; i++) {
              ctx.beginPath();
              ctx.ellipse(0, i * 16, 62 - Math.abs(i) * 4, 12, 0, 0, Math.PI);
              ctx.stroke();
            }
            ctx.fillRect(-4, -65, 8, 130);
          } else if (regionKey === 'skull') {
            ctx.beginPath();
            ctx.arc(0, -10, 52, 0, Math.PI * 2);
            ctx.stroke();
            ctx.fill();
            ctx.strokeRect(-22, -5, 16, 14);
            ctx.strokeRect(6, -5, 16, 14);
          } else if (regionKey === 'spine') {
            for (let y = -70; y <= 60; y += 22) {
              ctx.fillRect(-18, y, 36, 16);
              ctx.strokeRect(-18, y, 36, 16);
            }
          } else if (regionKey === 'upper') {
            ctx.fillRect(-14, -75, 10, 140);
            ctx.fillRect(6, -75, 10, 140);
          } else {
            ctx.beginPath();
            ctx.ellipse(-28, -20, 26, 35, -0.3, 0, Math.PI * 2);
            ctx.ellipse(28, -20, 26, 35, 0.3, 0, Math.PI * 2);
            ctx.stroke();
            ctx.fill();
          }
        }
        ctx.restore();

        ctx.shadowBlur = 0;
        ctx.fillStyle = '#38bdf8';
        ctx.font = 'bold 12px monospace';
        ctx.fillText('R', 12, 22);
        ctx.fillText(isCT ? 'CT AXIAL' : 'DR X-RAY', 145, 22);

        const techParams = isCT ? '120 kVp | 220 mAs | Slice: 1.5mm' : '75 kVp | 12 mAs | SID: 110cm';
        meta.innerHTML = '<strong style="color:#e2e8f0;">' + protocolTitle + '</strong><br><span>' + techParams + '</span>';
        dicomViewerBox.style.display = 'block';
      }

      devicePanel.addEventListener('click', function (e) {
        const cmd = e.target.getAttribute('data-cmd');
        if (!cmd) return;

        const regionVal = regionSelect ? regionSelect.value : 'chest';
        const titleText = (subProtocolSelect && subProtocolSelect.options[subProtocolSelect.selectedIndex])
          ? subProtocolSelect.options[subProtocolSelect.selectedIndex].text
          : 'فحص إشعاعي';

        if (cmd === 'xrayExpose') {
          setTimeout(function () {
            renderMedicalScan(regionVal, titleText, false);
          }, 1100);
        }

        if (cmd === 'ctScan' && ctSim.isScanning) {
          setTimeout(function () {
            renderMedicalScan(regionVal, titleText, true);
          }, 1800);
        }
      });

      // --- صالة الانتظار (Z: 0 إلى 6.5) ---
      const chairMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.4 });
      for (let i = 0; i < 4; i++) {
        const seat = new THREE.Mesh(new THREE.BoxGeometry(0.65, 0.45, 0.65), chairMat);
        seat.position.set(-4.5 + i * 0.9, 0.225, 5.2);
        seat.castShadow = true;
        scene.add(seat);
      }

      // =========================================================
      // 6.8 مكتب وكمبيوتر الاستقبال ثلاثي الأبعاد ونظام RIS
      // =========================================================
      (function buildReceptionPCAndRIS() {
        // نقل مكتب الاستقبال إلى موقع مناسب في صالة الانتظار بعيداً عن الدرع
        const deskX = -3.6;
        const deskZ = 2.6;

        const pcStation = new THREE.Group();
        pcStation.position.set(deskX, 0, deskZ);
        pcStation.rotation.y = Math.PI / 6;
        scene.add(pcStation);

        const deskMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.3, metalness: 0.5 });
        const pcBlackMat = new THREE.MeshStandardMaterial({ color: 0x05070a, roughness: 0.2, metalness: 0.8 });
        const screenGlowMat = new THREE.MeshBasicMaterial({ color: 0x0ea5e9 });

        const deskTop = new THREE.Mesh(new THREE.BoxGeometry(1.8, 0.08, 0.9), deskMat);
        deskTop.position.set(0, 0.85, 0);
        deskTop.castShadow = true;
        deskTop.receiveShadow = true;
        pcStation.add(deskTop);

        const legL = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.85, 0.8), deskMat);
        legL.position.set(-0.8, 0.425, 0);
        const legR = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.85, 0.8), deskMat);
        legR.position.set(0.8, 0.425, 0);
        pcStation.add(legL, legR);

        const monitorStand = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.2, 0.12), pcBlackMat);
        monitorStand.position.set(0, 0.95, -0.1);
        const monitorFrame = new THREE.Mesh(new THREE.BoxGeometry(0.85, 0.5, 0.05), pcBlackMat);
        monitorFrame.position.set(0, 1.25, -0.1);
        const monitorScreen = new THREE.Mesh(new THREE.PlaneGeometry(0.79, 0.44), screenGlowMat);
        monitorScreen.position.set(0, 1.25, -0.072);
        const keyboard = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.02, 0.18), pcBlackMat);
        keyboard.position.set(0, 0.9, 0.18);
        pcStation.add(monitorStand, monitorFrame, monitorScreen, keyboard);

        pcStation.updateMatrixWorld(true);
        makeWallSolid(deskTop, false);

        // قائمة مرضى متنوعة تغطي كافة المحاور والأقسام الخمسة بالتتابع
        const rotatingPatients = [
          { id: 'RAD-101', name: 'سارة أحمد محمود', age: 27, gender: 'female', device: 'X-Ray', region: 'chest', protoIdx: 1, reason: 'ضيق تنفس -> صدر جانبي (Chest Lateral - المحور الجانبي)' },
          { id: 'RAD-102', name: 'محمد خالد العلي', age: 34, gender: 'male', device: 'CT', region: 'skull', protoIdx: 7, reason: 'صداع حاد -> مقطعية دماغ (CT Brain Axial - المحور العرضي)' },
          { id: 'RAD-103', name: 'نور الهدى يوسف', age: 22, gender: 'female', device: 'X-Ray', region: 'upper', protoIdx: 4, reason: 'ألم رسغ -> عظم زورقي مائل (Scaphoid Oblique 15°)' },
          { id: 'RAD-104', name: 'عبدالله سامي حسن', age: 48, gender: 'male', device: 'X-Ray', region: 'spine', protoIdx: 6, reason: 'ألم أسفل الظهر -> قطنية مائلة (Lumbar Oblique 45°)' },
          { id: 'RAD-105', name: 'مريم طارق إبراهيم', age: 31, gender: 'female', device: 'CT', region: 'chest', protoIdx: 8, reason: 'ألم بطن -> مقطعية بطن وحوض (CT Abdomen Coronal/Axial)' },
          { id: 'RAD-106', name: 'عمر زياد الخطيب', age: 29, gender: 'male', device: 'X-Ray', region: 'lower', protoIdx: 3, reason: 'التواء كاحل -> كاحل محوري/مائل (Ankle Mortise 15°)' },
          { id: 'RAD-107', name: 'ليلى حسن النجار', age: 36, gender: 'female', device: 'X-Ray', region: 'skull', protoIdx: 2, reason: 'التهاب جيوب -> جيوب أنفية (Sinuses Waters View)' }
        ];

        let currentPatientIndex = 0;

        const risModal = document.createElement('div');
        risModal.id = 'ris-computer-modal';
        Object.assign(risModal.style, {
          display: 'none',
          position: 'fixed',
          inset: '0',
          backgroundColor: 'rgba(4, 8, 16, 0.85)',
          backdropFilter: 'blur(8px)',
          webkitBackdropFilter: 'blur(8px)',
          zIndex: '10005',
          alignItems: 'center',
          justifyContent: 'center',
          padding: '12px',
          direction: 'rtl',
          fontFamily: '"Segoe UI", Tahoma, Arial, sans-serif'
        });

        risModal.innerHTML = `
          <div style="background:#0f172a; border:2px solid #38bdf8; border-radius:16px; width:100%; max-width:440px; max-height:88vh; overflow-y:auto; color:#f8fafc; box-shadow:0 20px 50px rgba(0,0,0,0.9);">
            <div style="background:#1e293b; padding:10px 14px; display:flex; justify-content:space-between; align-items:center; border-bottom:1px solid #38bdf8;">
              <div style="display:flex; align-items:center; gap:8px;">
                <span style="font-size:18px;">💻</span>
                <strong style="color:#38bdf8; font-size:14px;">نظام استقبال قسم الأشعة (Tech X-Ray RIS)</strong>
              </div>
              <button id="close-ris-btn" type="button" style="background:#ef4444; color:#fff; border:none; border-radius:6px; padding:3px 10px; font-weight:bold; cursor:pointer;">✕</button>
            </div>

            <div style="padding:12px 14px; font-size:12.5px;">
              <div style="margin-bottom:10px;">
                <label style="color:#94a3b8; font-size:11px; display:block; margin-bottom:4px;">اختر المريض القادم للقسم:</label>
                <select id="ris-patient-select" style="width:100%; padding:7px; background:#1e293b; color:#fff; border:1px solid #38bdf8; border-radius:8px; font-weight:bold;"></select>
              </div>

              <div id="ris-patient-card" style="background:#1e293b; border-right:4px solid #eab308; padding:10px; border-radius:8px; margin-bottom:12px; line-height:1.6;"></div>

              <div style="background:#162032; padding:9px; border-radius:8px; margin-bottom:8px; border:1px solid #334155;">
                <div style="font-weight:bold; color:#e2e8f0; margin-bottom:6px;">1. السلام والتأكد من الهوية والمعلومات:</div>
                <button id="btn-greet-verify" type="button" style="width:100%; padding:7px; background:#0284c7; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">
                  👋 إلقاء السلام ومطابقة الاسم والداعي للتصوير
                </button>
              </div>

              <div style="background:#162032; padding:9px; border-radius:8px; margin-bottom:8px; border:1px solid #334155;">
                <div style="font-weight:bold; color:#e2e8f0; margin-bottom:6px;">2. هل ترتدي أي معادن (ساعة، هاتف، مفاتيح، حزام)؟</div>
                <div style="display:grid; grid-template-columns:1fr 1fr; gap:6px;">
                  <button id="btn-metal-yes" type="button" style="padding:6px; background:#b45309; color:#fff; border:none; border-radius:6px; cursor:pointer;">نعم (اطلب خلعها)</button>
                  <button id="btn-metal-no" type="button" style="padding:6px; background:#15803d; color:#fff; border:none; border-radius:6px; cursor:pointer;">لا / تم خلع المعادن ✓</button>
                </div>
              </div>

              <div id="ris-pregnancy-box" style="display:none; background:#2a1628; padding:9px; border-radius:8px; margin-bottom:10px; border:1px solid #ec4899;">
                <div style="font-weight:bold; color:#f472b6; margin-bottom:6px;">3. سؤال إجباري للإناث (الحالة الاجتماعية والحمل):</div>
                <div style="display:grid; grid-template-columns:1fr 1fr; gap:6px;">
                  <button id="btn-not-married" type="button" style="padding:6px; background:#3b82f6; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">ليست متزوجة ✓</button>
                  <button id="btn-married-no-preg" type="button" style="padding:6px; background:#db2777; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">متزوجة (لا يوجد حمل ✓)</button>
                </div>
              </div>

              <div id="ris-dialogue-log" style="background:#090d16; padding:8px; border-radius:6px; color:#38bdf8; font-size:11.5px; margin-bottom:10px; min-height:36px; border:1px dashed #334155;">
                بانتظار بدء التحقق مع المريض...
              </div>

              <button id="btn-approve-scan" type="button" disabled style="width:100%; padding:10px; background:#334155; color:#94a3b8; border:none; border-radius:8px; font-weight:bold; font-size:13px; cursor:not-allowed;">
                🔒 أكمل الأسئلة أولاً لإرسال المريض للتصوير
              </button>
            </div>
          </div>
        `;
        document.body.appendChild(risModal);

        const patSelect = document.getElementById('ris-patient-select');
        const patCard = document.getElementById('ris-patient-card');
        const pregBox = document.getElementById('ris-pregnancy-box');
        const logBox = document.getElementById('ris-dialogue-log');
        const approveBtn = document.getElementById('btn-approve-scan');

        let checks = { greeted: false, metal: false, pregnancy: false };

        function checkAllCompleted() {
          if (checks.greeted && checks.metal && checks.pregnancy) {
            approveBtn.disabled = false;
            approveBtn.style.background = '#16a34a';
            approveBtn.style.color = '#ffffff';
            approveBtn.style.cursor = 'pointer';
            approveBtn.innerText = '📁 أرشفة الملف وإدخال المريض للغرفة المطلوبة ✓';
          } else {
            approveBtn.disabled = true;
            approveBtn.style.background = '#334155';
            approveBtn.style.color = '#94a3b8';
            approveBtn.style.cursor = 'not-allowed';
            approveBtn.innerText = '🔒 أكمل الأسئلة أولاً لإرسال المريض للتصوير';
          }
        }

        function syncPatientToRIS(index) {
          const p = rotatingPatients[index % rotatingPatients.length];
          checks = { greeted: false, metal: false, pregnancy: p.gender === 'male' };

          if (patSelect) {
            patSelect.innerHTML = '<option value="0">' + p.name + ' - ' + p.reason + '</option>';
          }

          patCard.innerHTML =
            '<div><strong>الاسم الكامل:</strong> ' + p.name + ' <span style="color:#94a3b8;">(' + p.id + ')</span></div>' +
            '<div><strong>العمر / الجنس:</strong> ' + p.age + ' سنة | ' + (p.gender === 'female' ? 'أنثى 👩' : 'ذكر 👨') + '</div>' +
            '<div style="color:#fde047;"><strong>الداعي والمحور:</strong> ' + p.reason + '</div>';

          pregBox.style.display = (p.gender === 'female') ? 'block' : 'none';
          logBox.style.color = '#38bdf8';
          logBox.innerText = 'المريض (' + p.name + ') أمام مكتب الاستقبال. ابدأ بالسلام وتأكيد المعلومات.';
          checkAllCompleted();

          if (regionSelect && subProtocolSelect && DB[p.region]) {
            regionSelect.value = p.region;
            regionSelect.dispatchEvent(new Event('change'));
            setTimeout(function () {
              if (subProtocolSelect.options[p.protoIdx]) {
                subProtocolSelect.selectedIndex = p.protoIdx;
                subProtocolSelect.dispatchEvent(new Event('change'));
              }
            }, 60);
          }
        }

        patSelect.addEventListener('change', function () {
          syncPatientToRIS(currentPatientIndex);
        });

        document.getElementById('btn-greet-verify').addEventListener('click', function () {
          const p = rotatingPatients[currentPatientIndex % rotatingPatients.length];
          checks.greeted = true;
          logBox.style.color = '#38bdf8';
          logBox.innerText = 'التقني: أهلاً بك ' + p.name + '، تم التحقق من الهوية والداعي: ' + p.reason + '.';
          checkAllCompleted();
        });

        document.getElementById('btn-metal-yes').addEventListener('click', function () {
          checks.metal = false;
          logBox.style.color = '#fbbf24';
          logBox.innerText = 'التقني: يرجى خلع جميع المعادن (الهاتف، المفاتيح، الساعة، الحزام) ووضعها في الخزانة قبل الدخول.';
          checkAllCompleted();
        });

        document.getElementById('btn-metal-no').addEventListener('click', function () {
          checks.metal = true;
          logBox.style.color = '#4ade80';
          logBox.innerText = 'المريض: تم خلع جميع المعادن ولا أرتدي أي أجسام معدنية.';
          checkAllCompleted();
        });

        document.getElementById('btn-not-married').addEventListener('click', function () {
          checks.pregnancy = true;
          logBox.style.color = '#4ade80';
          logBox.innerText = 'المريضة: غير متزوجة — تم توثيق السلامة من الحمل في النظام.';
          checkAllCompleted();
        });

        document.getElementById('btn-married-no-preg').addEventListener('click', function () {
          checks.pregnancy = true;
          logBox.style.color = '#4ade80';
          logBox.innerText = 'المريضة: متزوجة ولا يوجد حمل مؤكد — تم توثيق الإقرار في النظام.';
          checkAllCompleted();
        });

        approveBtn.addEventListener('click', function () {
          const p = rotatingPatients[currentPatientIndex % rotatingPatients.length];
          risModal.style.display = 'none';
          if (typeof statusMsg !== 'undefined' && statusMsg) {
            statusMsg.textContent = '📁 تم أرشفة ملف (' + p.name + ') ويتوجه الآن إلى غرفة ' + p.device;
          }
          if (typeof roomBadge !== 'undefined' && roomBadge) {
            roomBadge.textContent = 'المريض المعتمد: ' + p.name + ' (' + p.device + ')';
          }
          if (typeof window.dispatchApprovedPatient === 'function') {
            window.dispatchApprovedPatient(p.device);
          }
        });

        document.getElementById('close-ris-btn').addEventListener('click', function () {
          risModal.style.display = 'none';
        });

        risModal.addEventListener('click', function (e) {
          if (e.target === risModal) risModal.style.display = 'none';
        });

        setTimeout(function () {
          syncPatientToRIS(0);
        }, 400);

        // فتح شاشة نظام الاستقبال تلقائياً عند اقتراب التقني من المكتب
        const deskPos = new THREE.Vector3(deskX, 0, deskZ);
        let wasNearDesk = false;

        setInterval(function () {
          if (typeof player === 'undefined' || !player || !player.position) return;
          const dist = player.position.distanceTo(deskPos);
          if (dist <= 2.4) {
            if (!wasNearDesk) {
              wasNearDesk = true;
              risModal.style.display = 'flex';
            }
          } else if (dist > 3.2) {
            wasNearDesk = false;
          }
        }, 250);

        // =========================================================
        // 6.85 نظام حركة المريض (الدخول والمغادرة وتقييم الكرايتيريا)
        // =========================================================
        const patientActor = new THREE.Group();
        const actorGownMat = new THREE.MeshStandardMaterial({ color: 0x38bdf8, roughness: 0.7 });
        const actorSkinMat = new THREE.MeshStandardMaterial({ color: 0xe2a76f, roughness: 0.5 });

        const actorBody = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.28, 1.05, 16), actorGownMat);
        actorBody.position.y = 1.0;
        actorBody.castShadow = true;
        const actorLegs = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.18, 0.55, 16), actorGownMat);
        actorLegs.position.y = 0.28;
        const actorHead = new THREE.Mesh(new THREE.SphereGeometry(0.21, 18, 18), actorSkinMat);
        actorHead.position.y = 1.75;
        actorHead.castShadow = true;

        patientActor.add(actorBody, actorLegs, actorHead);

        const waitingAreaPos = new THREE.Vector3(-4.2, 0, 4.2);
        const exitGatePos = new THREE.Vector3(4.3, 0, 8.8);
        patientActor.position.copy(waitingAreaPos);
        patientActor.visible = true;
        scene.add(patientActor);
        window.waitingPatientActor = patientActor;

        let moveQueue = [];
        let moveState = 'idle'; // 'idle' | 'entering' | 'leaving'
        let activeTargetRoom = 'X-Ray';

        const roomsCoordinates = {
          'X-Ray': [
            new THREE.Vector3(0, 0, -2.5),
            new THREE.Vector3(0, 0, -6.5),
            new THREE.Vector3(0, 0, -8.8)
          ],
          'CT': [
            new THREE.Vector3(11, 0, -2.5),
            new THREE.Vector3(11, 0, -6.5),
            new THREE.Vector3(11, 0, -8.3)
          ]
        };

        // إضافة قسم تقييم الكرايتيريا وزر المغادرة داخل شاشة DICOM
        if (dicomViewerBox) {
          const evalBox = document.createElement('div');
          evalBox.id = 'criteria-eval-box';
          evalBox.style.cssText = 'margin-top:6px; padding-top:6px; border-top:1px dashed #334155; font-size:10.5px;';
          evalBox.innerHTML =
            '<div style="color:#4ade80; font-weight:bold; margin-bottom:3px;">📋 تقييم الكرايتيريا (Image Criteria):</div>' +
            '<ul style="margin:0 0 6px 0; padding-right:16px; color:#cbd5e1; line-height:1.4;">' +
              '<li>السنتر والتغطية التشريحية: <strong>ممتاز (100%)</strong></li>' +
              '<li>الوضوح والتباين (kVp/mAs): <strong>مطابق للمعايير</strong></li>' +
              '<li>عدم وجود حركة أو معادن: <strong>ناجح ✓</strong></li>' +
            '</ul>' +
            '<button id="btn-finish-patient" type="button" style="width:100%; padding:6px; background:linear-gradient(135deg, #16a34a, #15803d); color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">' +
              '✅ اعتماد التقييم ومغادرة المريض' +
            '</button>';
          dicomViewerBox.appendChild(evalBox);

          document.getElementById('btn-finish-patient').addEventListener('click', function () {
            dicomViewerBox.style.display = 'none';
            xraySim.patient.visible = false;
            ctSim.patient.visible = false;

            const doorX = activeTargetRoom === 'CT' ? 11 : 0;
            patientActor.position.set(doorX, 0, -7.2);
            patientActor.visible = true;
            moveState = 'leaving';
            moveQueue = [
              new THREE.Vector3(doorX, 0, -3.5),
              new THREE.Vector3(4.3, 0, 2.5),
              exitGatePos
            ];
          });
        }

        window.dispatchApprovedPatient = function (targetRoom) {
          activeTargetRoom = targetRoom === 'CT' ? 'CT' : 'X-Ray';
          xraySim.patient.visible = false;
          ctSim.patient.visible = false;

          patientActor.position.copy(waitingAreaPos);
          patientActor.visible = true;
          moveQueue = roomsCoordinates[activeTargetRoom].slice();
          moveState = 'entering';
        };

        setInterval(function () {
          if (moveState === 'idle' || moveQueue.length === 0) return;

          const targetPt = moveQueue[0];
          const dist = patientActor.position.distanceTo(targetPt);

          if (dist > 0.25) {
            const dir = new THREE.Vector3().subVectors(targetPt, patientActor.position).normalize();
            patientActor.position.x += dir.x * 0.085;
            patientActor.position.z += dir.z * 0.085;
            patientActor.lookAt(targetPt.x, patientActor.position.y, targetPt.z);
          } else {
            moveQueue.shift();
            if (moveQueue.length === 0) {
              if (moveState === 'entering') {
                moveState = 'idle';
                patientActor.visible = false;
                if (activeTargetRoom === 'X-Ray') {
                  xraySim.patient.visible = true;
                  ctSim.patient.visible = false;
                } else {
                  ctSim.patient.visible = true;
                  xraySim.patient.visible = false;
                }
              } else if (moveState === 'leaving') {
                moveState = 'idle';
                currentPatientIndex++;
                patientActor.position.copy(waitingAreaPos);
                patientActor.visible = true;
                syncPatientToRIS(currentPatientIndex);
              }
            }
          }
        }, 20);
      })();

      // =========================================================
      // 6.9 نظام كاميرات المراقبة وجهاز التسجيل (3D CCTV & DVR)
      // =========================================================
      (function buildCCTVAndDVRSystem() {
        const camBodyMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.3, metalness: 0.8 });
        const lensMat = new THREE.MeshStandardMaterial({ color: 0x020617, roughness: 0.1, metalness: 0.9 });
        const recLedMat = new THREE.MeshBasicMaterial({ color: 0xef4444 });

        // إحداثيات الكاميرات الخمس متوافقة تماماً مع أبعاد المبنى والغرف
        const cctvNodes = [
          { id: 'CAM-01', name: 'المدخل الخارجي (Tech X-Ray)', pos: [9.5, 3.9, 13.5], lookAt: [4.3, 1.2, 6.8] },
          { id: 'CAM-02', name: 'صالة الاستقبال والانتظار', pos: [-7.8, 3.8, 5.8], lookAt: [-2.0, 1.0, 1.5] },
          { id: 'CAM-03', name: 'الساحة الرئيسية والممرات', pos: [17.8, 3.8, -1.0], lookAt: [4.5, 1.0, -5.0] },
          { id: 'CAM-04', name: 'داخل غرفة X-Ray', pos: [-7.8, 3.8, -14.8], lookAt: [0, 1.0, -10.5] },
          { id: 'CAM-05', name: 'داخل غرفة CT Scanner', pos: [17.8, 3.8, -14.8], lookAt: [11, 1.0, -10.5] }
        ];

        const virtualCameras = [];

        cctvNodes.forEach(function (node) {
          const camGroup = new THREE.Group();
          camGroup.position.set(node.pos[0], node.pos[1], node.pos[2]);

          const housing = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.18, 0.42), camBodyMat);
          const lens = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, 0.08, 16), lensMat);
          lens.rotation.x = Math.PI / 2;
          lens.position.z = 0.22;

          const led = new THREE.Mesh(new THREE.SphereGeometry(0.02, 8, 8), recLedMat);
          led.position.set(0.07, 0.06, 0.21);

          camGroup.add(housing, lens, led);
          camGroup.lookAt(node.lookAt[0], node.lookAt[1], node.lookAt[2]);
          scene.add(camGroup);

          const vCam = new THREE.PerspectiveCamera(65, 1.72, 0.2, 60);
          vCam.position.set(node.pos[0], node.pos[1], node.pos[2]);
          vCam.lookAt(node.lookAt[0], node.lookAt[1], node.lookAt[2]);
          virtualCameras.push({
            id: node.id,
            name: node.name,
            camObj: vCam
          });
        });

        // مجسم جهاز التسجيل (DVR / NVR Rack) في زاوية مناسبة بعيداً عن الدرع
        const dvrPos = new THREE.Vector3(-2.1, 0, 2.6);
        const dvrGroup = new THREE.Group();
        dvrGroup.position.copy(dvrPos);
        scene.add(dvrGroup);

        const dvrRack = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.9, 0.55), camBodyMat);
        dvrRack.position.y = 0.45;
        dvrRack.castShadow = true;
        const dvrUnit = new THREE.Mesh(
          new THREE.BoxGeometry(0.55, 0.14, 0.45),
          new THREE.MeshStandardMaterial({ color: 0x020617, metalness: 0.9 })
        );
        dvrUnit.position.y = 0.97;
        const dvrStatusLed = new THREE.Mesh(
          new THREE.BoxGeometry(0.15, 0.02, 0.02),
          new THREE.MeshBasicMaterial({ color: 0x22c55e })
        );
        dvrStatusLed.position.set(0, 0.97, 0.23);
        dvrGroup.add(dvrRack, dvrUnit, dvrStatusLed);

        dvrGroup.updateMatrixWorld(true);
        makeWallSolid(dvrRack, false);

        // ذاكرة التخزين الدائرية للقطات (DVR Circular Buffer)
        const dvrStorage = [];
        const MAX_DVR_FRAMES = 60;
        let activeCamIdx = 0;
        let isPlaybackMode = false;

        // زر فتح شاشة كاميرات المراقبة
        const dvrBtn = document.createElement('button');
        dvrBtn.type = 'button';
        dvrBtn.innerHTML = '📹 كاميرات المراقبة (DVR)';
        Object.assign(dvrBtn.style, {
          position: 'fixed',
          top: '62px',
          right: '14px',
          background: 'rgba(15, 23, 42, 0.85)',
          color: '#f8fafc',
          border: '1px solid #ef4444',
          borderRadius: '20px',
          padding: '6px 12px',
          fontSize: '11.5px',
          fontWeight: 'bold',
          zIndex: '40',
          cursor: 'pointer',
          backdropFilter: 'blur(8px)',
          webkitBackdropFilter: 'blur(8px)',
          touchAction: 'manipulation'
        });
        document.body.appendChild(dvrBtn);

        // نافذة نظام NVR / DVR
        const dvrModal = document.createElement('div');
        Object.assign(dvrModal.style, {
          display: 'none',
          position: 'fixed',
          inset: '0',
          backgroundColor: 'rgba(2, 6, 15, 0.88)',
          backdropFilter: 'blur(8px)',
          webkitBackdropFilter: 'blur(8px)',
          zIndex: '10010',
          alignItems: 'center',
          justifyContent: 'center',
          padding: '12px',
          direction: 'rtl',
          fontFamily: '"Segoe UI", Tahoma, Arial, sans-serif'
        });

        dvrModal.innerHTML = `
          <div style="background:#090d16; border:2px solid #334155; border-radius:14px; width:100%; max-width:460px; overflow:hidden; color:#f8fafc; box-shadow:0 20px 50px rgba(0,0,0,0.9);">
            <div style="background:#1e293b; padding:9px 14px; display:flex; justify-content:space-between; align-items:center; border-bottom:1px solid #334155;">
              <span style="font-weight:bold; font-size:13px; color:#38bdf8;">📹 نظام المراقبة والتسجيل (NVR / DVR System)</span>
              <button id="close-dvr-modal" type="button" style="background:#ef4444; color:#fff; border:none; border-radius:6px; padding:2px 9px; font-weight:bold; cursor:pointer;">✕</button>
            </div>

            <div style="padding:10px;">
              <div id="cctv-cam-tabs" style="display:flex; flex-wrap:wrap; gap:4px; margin-bottom:8px;"></div>

              <div style="position:relative; background:#000; border:1px solid #475569; border-radius:8px; overflow:hidden;">
                <img id="cctv-screen-img" alt="CCTV Feed" style="width:100%; height:210px; object-fit:cover; display:block; filter:contrast(1.1) saturate(0.85);" />
                <div id="cctv-hud-top" style="position:absolute; top:8px; left:10px; right:10px; display:flex; justify-content:space-between; font-size:11px; font-family:monospace; text-shadow:1px 1px 2px #000;">
                  <span id="cctv-cam-label" style="color:#38bdf8; font-weight:bold;">CAM-01</span>
                  <span id="cctv-rec-status" style="color:#ef4444; font-weight:bold;">● REC LIVE</span>
                </div>
                <div id="cctv-timestamp" style="position:absolute; bottom:6px; left:10px; font-size:10px; font-family:monospace; color:#cbd5e1; text-shadow:1px 1px 2px #000;"></div>
              </div>

              <div style="background:#162032; border:1px solid #334155; border-radius:8px; padding:8px; margin-top:8px;">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px; font-size:11px;">
                  <span style="color:#eab308; font-weight:bold;">⏪ الرجوع للتسجيلات المحفوظة (DVR Archive):</span>
                  <button id="btn-live-mode" type="button" style="background:#16a34a; color:#fff; border:none; border-radius:5px; padding:3px 10px; font-size:11px; font-weight:bold; cursor:pointer;">العودة للبث المباشر LIVE</button>
                </div>
                <input id="dvr-timeline-slider" type="range" min="0" max="0" value="0" style="width:100%; accent-color:#38bdf8; cursor:pointer;" />
                <div id="dvr-storage-info" style="font-size:10px; color:#94a3b8; margin-top:4px; text-align:center;">
                  جاري تسجيل البيانات في ذاكرة الجهاز...
                </div>
              </div>
            </div>
          </div>
        `;
        document.body.appendChild(dvrModal);

        const tabsBox = document.getElementById('cctv-cam-tabs');
        const screenImg = document.getElementById('cctv-screen-img');
        const camLabel = document.getElementById('cctv-cam-label');
        const recStatus = document.getElementById('cctv-rec-status');
        const timeLabel = document.getElementById('cctv-timestamp');
        const slider = document.getElementById('dvr-timeline-slider');
        const storageInfo = document.getElementById('dvr-storage-info');

        virtualCameras.forEach(function (c, idx) {
          const b = document.createElement('button');
          b.type = 'button';
          b.innerText = c.id + ': ' + c.name.split(' ')[0];
          Object.assign(b.style, {
            padding: '4px 8px',
            fontSize: '10.5px',
            background: idx === 0 ? '#0284c7' : '#1e293b',
            color: '#fff',
            border: '1px solid #38bdf8',
            borderRadius: '6px',
            cursor: 'pointer'
          });
          b.addEventListener('click', function () {
            activeCamIdx = idx;
            isPlaybackMode = false;
            Array.from(tabsBox.children).forEach(function (btn, i) {
              btn.style.background = (i === idx) ? '#0284c7' : '#1e293b';
            });
            captureAndShowFrame();
          });
          tabsBox.appendChild(b);
        });

        function captureAndShowFrame() {
          if (dvrModal.style.display === 'none' && dvrStorage.length >= MAX_DVR_FRAMES) return;

          const target = virtualCameras[activeCamIdx];
          const origSize = new THREE.Vector2();
          renderer.getSize(origSize);

          renderer.setSize(380, 220, false);
          renderer.render(scene, target.camObj);
          const frameData = renderer.domElement.toDataURL('image/jpeg', 0.65);

          renderer.setSize(origSize.x, origSize.y, false);
          if (typeof camera !== 'undefined') renderer.render(scene, camera);

          const nowStr = new Date().toLocaleTimeString('en-GB');
          dvrStorage.push({ camId: target.id, camName: target.name, time: nowStr, img: frameData });
          if (dvrStorage.length > MAX_DVR_FRAMES) dvrStorage.shift();

          slider.max = Math.max(0, dvrStorage.length - 1);
          storageInfo.innerText = 'المقاطع المسجلة في الذاكرة: ' + dvrStorage.length + ' لقطة (اسحب الشريط للرجوع بالزمن)';

          if (!isPlaybackMode) {
            slider.value = slider.max;
            screenImg.src = frameData;
            camLabel.innerText = target.id + ' | ' + target.name;
            recStatus.style.color = '#ef4444';
            recStatus.innerText = '● REC LIVE';
            timeLabel.innerText = 'LIVE • ' + nowStr;
          }
        }

        slider.addEventListener('input', function () {
          const idx = parseInt(this.value, 10);
          const record = dvrStorage[idx];
          if (!record) return;
          isPlaybackMode = true;
          screenImg.src = record.img;
          camLabel.innerText = record.camId + ' | ' + record.camName;
          recStatus.style.color = '#eab308';
          recStatus.innerText = '⏪ PLAYBACK ARCHIVE';
          timeLabel.innerText = 'REC • ' + record.time;
        });

        document.getElementById('btn-live-mode').addEventListener('click', function () {
          isPlaybackMode = false;
          captureAndShowFrame();
        });

        dvrBtn.addEventListener('click', function () {
          dvrModal.style.display = 'flex';
          isPlaybackMode = false;
          captureAndShowFrame();
        });

        document.getElementById('close-dvr-modal').addEventListener('click', function () {
          dvrModal.style.display = 'none';
        });

        dvrModal.addEventListener('click', function (e) {
          if (e.target === dvrModal) dvrModal.style.display = 'none';
        });

        // تسجيل دوري كل 1.5 ثانية عند فتح الشاشة أو لملء الذاكرة الأولية
        setInterval(function () {
          if (dvrModal.style.display === 'flex' || dvrStorage.length < 15) {
            captureAndShowFrame();
          }
        }, 1500);
      })();

      // =========================================================
      // 7. درع الشكر والتقدير وطاولة العرض الفاخرة في صالة الانتظار
      // =========================================================
      (function buildWaitingRoomTrophyDisplay() {
        // إحداثيات زاوية صالة الانتظار (داخل الجدار الأيسر x = -8.5 وبجوار الكراسي)
        const waitRoomX = -6.8;
        const waitRoomZ = 2.8;

        const trophyStandGroup = new THREE.Group();
        trophyStandGroup.position.set(waitRoomX, 0, waitRoomZ);
        trophyStandGroup.rotation.y = Math.PI / 4;
        scene.add(trophyStandGroup);

        // خامات الطاولة السوداء الفاخرة
        const tableBlackMat = new THREE.MeshStandardMaterial({
          color: 0x0b0d12,
          roughness: 0.2,
          metalness: 0.75
        });
        const tableGoldTrimMat = new THREE.MeshStandardMaterial({
          color: 0xc59b5f,
          roughness: 0.3,
          metalness: 0.85
        });

        // بناء مجسم الطاولة السوداء
        const tableTop = new THREE.Mesh(new THREE.BoxGeometry(1.7, 0.1, 1.0), tableBlackMat);
        tableTop.position.set(0, 0.9, 0);
        tableTop.castShadow = true;
        tableTop.receiveShadow = true;
        trophyStandGroup.add(tableTop);

        const tableTrim = new THREE.Mesh(new THREE.BoxGeometry(1.73, 0.03, 1.03), tableGoldTrimMat);
        tableTrim.position.set(0, 0.88, 0);
        trophyStandGroup.add(tableTrim);

        const tablePillar = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.85, 0.45), tableBlackMat);
        tablePillar.position.set(0, 0.45, 0);
        tablePillar.castShadow = true;
        trophyStandGroup.add(tablePillar);

        const tableBase = new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.06, 0.75), tableBlackMat);
        tableBase.position.set(0, 0.03, 0);
        trophyStandGroup.add(tableBase);

        // القاعدة المزدوجة السوداء والزرقاء للدرع (مطابقة للصورة: أسود عريض -> أزرق ضيق -> أسود زرقاوي عريض)
        const shieldGroup = new THREE.Group();
        shieldGroup.position.set(0, 0.95, 0);
        trophyStandGroup.add(shieldGroup);

        const glossyBlackBaseMat = new THREE.MeshStandardMaterial({ color: 0x050608, roughness: 0.12, metalness: 0.85 });
        const blueAcrylicMat = new THREE.MeshPhysicalMaterial({
          color: 0x1e40af,
          roughness: 0.15,
          metalness: 0.15,
          transparent: true,
          opacity: 0.88
        });

        const baseBottom = new THREE.Mesh(new THREE.BoxGeometry(1.16, 0.085, 0.36), glossyBlackBaseMat);
        baseBottom.position.set(0, 0.0425, 0);
        shieldGroup.add(baseBottom);

        const baseMiddleBlue = new THREE.Mesh(new THREE.BoxGeometry(0.68, 0.045, 0.24), blueAcrylicMat);
        baseMiddleBlue.position.set(0, 0.105, 0);
        shieldGroup.add(baseMiddleBlue);

        const baseTopBlack = new THREE.Mesh(new THREE.BoxGeometry(0.98, 0.04, 0.28), glossyBlackBaseMat);
        baseTopBlack.position.set(0, 0.1475, 0);
        shieldGroup.add(baseTopBlack);

        // رسم محتوى الدرع والنصوص بدقة عالية مع حواف مشطوفة مطابقة للصورة
        const trophyCanvas = document.createElement('canvas');
        trophyCanvas.width = 1024;
        trophyCanvas.height = 1400;
        const ctx = trophyCanvas.getContext('2d');

        ctx.clearRect(0, 0, 1024, 1400);

        // رسم مسار الدرع المستدق من الأسفل والمقوس من الأعلى على الـ Canvas
        function traceShieldCanvasPath(insetX, insetY) {
          const topY = 20 + insetY;
          const botY = 1380 - insetY;
          const topLeftX = 50 + insetX;
          const topRightX = 974 - insetX;
          const botLeftX = 165 + insetX;
          const botRightX = 859 - insetX;

          ctx.beginPath();
          ctx.moveTo(botLeftX, botY);
          ctx.lineTo(botRightX, botY);
          ctx.lineTo(topRightX, topY + 35);
          ctx.quadraticCurveTo(755, topY + 95, 512, topY - 12);
          ctx.quadraticCurveTo(269, topY + 95, topLeftX, topY + 35);
          ctx.closePath();
        }

        // خلفية زجاجية مصنفرة (Frosted Glass)
        traceShieldCanvasPath(0, 0);
        const grad = ctx.createLinearGradient(0, 0, 1024, 1400);
        grad.addColorStop(0, 'rgba(226, 232, 240, 0.88)');
        grad.addColorStop(0.5, 'rgba(241, 245, 249, 0.82)');
        grad.addColorStop(1, 'rgba(203, 213, 225, 0.90)');
        ctx.fillStyle = grad;
        ctx.fill();

        // الحافة المشطوفة اللامعة حول الدرع (Bevel Border)
        ctx.save();
        ctx.strokeStyle = 'rgba(255, 255, 255, 0.95)';
        ctx.lineWidth = 14;
        ctx.stroke();

        traceShieldCanvasPath(28, 28);
        ctx.strokeStyle = 'rgba(148, 163, 184, 0.55)';
        ctx.lineWidth = 6;
        ctx.stroke();
        ctx.restore();

        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';

        ctx.font = 'bold 34px Arial, sans-serif';
        ctx.fillStyle = '#1e293b';
        ctx.fillText('WORLD RADIOGRAPHY DAY', 512, 135);

        ctx.font = 'bold 42px "Segoe UI", Tahoma, Arial, sans-serif';
        ctx.fillStyle = '#1e293b';
        ctx.fillText('كلية التعليم التقني', 512, 230);
        ctx.fillText('قسم المهن الطبية المساندة', 512, 295);
        ctx.fillText('تخصص تكنولوجيا الأشعة', 512, 360);

        ctx.font = 'bold 54px "Segoe UI", Tahoma, Arial, sans-serif';
        ctx.fillStyle = '#b48238';
        ctx.shadowColor = 'rgba(0,0,0,0.15)';
        ctx.shadowBlur = 3;
        ctx.fillText('درع شكر وتقدير', 512, 445);
        ctx.shadowBlur = 0;

        ctx.font = 'bold 38px "Segoe UI", Tahoma, Arial, sans-serif';
        ctx.fillStyle = '#1e293b';
        ctx.fillText('تتقدم كلية التعليم التقني', 512, 525);
        ctx.fillText('ممثلة بقسم المهن الطبية المساندة', 512, 585);
        ctx.fillText('تخصص تكنولوجيا الأشعة', 512, 645);
        ctx.fillText('بخالص الشكر والتقدير إلى:', 512, 705);

        ctx.font = 'bold 64px Arial, sans-serif';
        ctx.fillStyle = '#b48238';
        ctx.shadowColor = 'rgba(0,0,0,0.2)';
        ctx.shadowBlur = 4;
        ctx.fillText('Tech X-Ray Team', 512, 792);
        ctx.shadowBlur = 0;

        const closingLines = [
          'تقديرًا لجهود أعضاء',
          'الفريق ومشاركتهم الفاعلة',
          'وإسهاماتهم المتميزة في',
          'فعاليات اليوم العالمي للأشعة،',
          'وتثمينًا لعطائهم وتعاونهم،',
          'مع أطيب الأمنيات بدوام التميز والنجاح.'
        ];
        ctx.font = 'bold 35px "Segoe UI", Tahoma, Arial, sans-serif';
        ctx.fillStyle = '#0f172a';
        closingLines.forEach(function (line, index) {
          ctx.fillText(line, 512, 875 + (index * 58));
        });

        const shieldTexture = new THREE.CanvasTexture(trophyCanvas);
        shieldTexture.anisotropy = 8;

        // مجسم الدرع الزجاجي المستدق من الأسفل والمقوس من الأعلى (مطابق للصورة)
        const topW = 0.92;
        const botW = 0.70;
        const shieldH = 1.28;
        const shieldShape = new THREE.Shape();
        shieldShape.moveTo(-botW / 2, 0);
        shieldShape.lineTo(botW / 2, 0);
        shieldShape.lineTo(topW / 2, shieldH);
        shieldShape.quadraticCurveTo(topW * 0.25, shieldH - 0.11, 0, shieldH + 0.04);
        shieldShape.quadraticCurveTo(-topW * 0.25, shieldH - 0.11, -topW / 2, shieldH);
        shieldShape.closePath();

        const extrudeSettings = {
          depth: 0.04,
          bevelEnabled: true,
          bevelSegments: 3,
          steps: 1,
          bevelSize: 0.01,
          bevelThickness: 0.01
        };
        const glassBodyGeo = new THREE.ExtrudeGeometry(shieldShape, extrudeSettings);
        const glassBodyMat = new THREE.MeshPhysicalMaterial({
          color: 0xf8fafc,
          roughness: 0.15,
          metalness: 0.05,
          transmission: 0.5,
          transparent: true,
          opacity: 0.85
        });

        const glassBody = new THREE.Mesh(glassBodyGeo, glassBodyMat);
        glassBody.position.set(0, 0.168, -0.02);
        shieldGroup.add(glassBody);

        const faceGeo = new THREE.PlaneGeometry(topW * 0.98, shieldH * 0.98);
        const faceMat = new THREE.MeshBasicMaterial({ map: shieldTexture, transparent: true });

        const frontFace = new THREE.Mesh(faceGeo, faceMat);
        frontFace.position.set(0, 0.168 + (shieldH * 0.49), 0.031);
        shieldGroup.add(frontFace);

        const backFace = new THREE.Mesh(faceGeo, faceMat);
        backFace.position.set(0, 0.168 + (shieldH * 0.49), -0.031);
        backFace.rotation.y = Math.PI;
        shieldGroup.add(backFace);

        // إضاءة موجهة لإبراز الدرع الزجاجي
        const trophyLight = new THREE.PointLight(0xfffbeb, 0.9, 4.5);
        trophyLight.position.set(0, 2.6, 0.8);
        trophyStandGroup.add(trophyLight);

        // تسجيل الطاولة في نظام التصادم الصلب
        trophyStandGroup.updateMatrixWorld(true);
        makeWallSolid(tableTop, false);

        // =========================================================
        // 7.5 نافذة العرض التلقائي للدرع عند الاقتراب من الطاولة
        // =========================================================
        const trophyPos = new THREE.Vector3(waitRoomX, 0, waitRoomZ);
        let wasNear = false;

        const modalOverlay = document.createElement('div');
        modalOverlay.id = 'trophy-auto-modal';
        Object.assign(modalOverlay.style, {
          display: 'none',
          position: 'fixed',
          inset: '0',
          backgroundColor: 'rgba(6, 10, 19, 0.78)',
          backdropFilter: 'blur(8px)',
          WebkitBackdropFilter: 'blur(8px)',
          zIndex: '10000',
          alignItems: 'center',
          justifyContent: 'center',
          padding: '16px',
          direction: 'rtl',
          fontFamily: '"Segoe UI", Tahoma, Arial, sans-serif',
          transition: 'opacity 0.3s ease'
        });

        modalOverlay.innerHTML = `
          <div style="
            background: linear-gradient(180deg, #f8fafc 0%, #e2e8f0 100%);
            border: 3px solid #b48238;
            border-radius: 22px 22px 14px 14px;
            padding: 18px 20px;
            width: 100%;
            max-width: 350px;
            max-height: 85vh;
            overflow-y: auto;
            text-align: center;
            color: #0f172a;
            box-shadow: 0 20px 50px rgba(0,0,0,0.85);
            position: relative;
          ">
            <button id="close-auto-trophy" type="button" style="
              position: absolute;
              top: 10px;
              left: 10px;
              background: #ef4444;
              color: #fff;
              border: none;
              border-radius: 50%;
              width: 28px;
              height: 28px;
              font-weight: bold;
              cursor: pointer;
            ">✕</button>

            <div style="font-size:12px; font-weight:800; color:#b48238; margin-bottom:4px;">🏆 تكريم خاص</div>
            <div style="font-size:13px; font-weight:800; color:#334155; letter-spacing:1px; margin-bottom:6px; direction:ltr;">
              WORLD RADIOGRAPHY DAY
            </div>
            <div style="font-size:14.5px; font-weight:bold; color:#1e293b; line-height:1.45;">
              كلية التعليم التقني<br>
              قسم المهن الطبية المساندة<br>
              تخصص تكنولوجيا الأشعة
            </div>

            <div style="font-size:20px; font-weight:900; color:#a87932; margin:10px 0;">
              درع شكر وتقدير
            </div>

            <div style="font-size:13.5px; font-weight:bold; color:#1e293b; line-height:1.55;">
              تتقدم كلية التعليم التقني<br>
              ممثلة بقسم المهن الطبية المساندة<br>
              تخصص تكنولوجيا الأشعة<br>
              بخالص الشكر والتقدير إلى:
            </div>

            <div style="font-size:23px; font-weight:900; color:#b48238; margin:8px 0; direction:ltr;">
              Tech X-Ray Team
            </div>

            <div style="font-size:13px; font-weight:bold; color:#0f172a; line-height:1.6;">
              تقديرًا لجهود أعضاء<br>
              الفريق ومشاركتهم الفاعلة<br>
              وإسهاماتهم المتميزة في<br>
              فعاليات اليوم العالمي للأشعة،<br>
              وتثمينًا لعطائهم وتعاونهم،<br>
              مع أطيب الأمنيات بدوام التميز والنجاح.
            </div>

            <div style="margin-top:12px; height:9px; background:#090d16; border-radius:4px; border-top:3px solid #1d4ed8;"></div>
          </div>
        `;
        document.body.appendChild(modalOverlay);

        const closeModal = function () { modalOverlay.style.display = 'none'; };
        document.getElementById('close-auto-trophy').addEventListener('click', closeModal);
        modalOverlay.addEventListener('click', function (e) { if (e.target === modalOverlay) closeModal(); });

        setInterval(function () {
          if (typeof player === 'undefined' || !player || !player.position) return;

          const dist = player.position.distanceTo(trophyPos);

          if (dist <= 2.8) {
            if (!wasNear) {
              wasNear = true;
              modalOverlay.style.display = 'flex';
            }
          } else if (dist > 3.5) {
            if (wasNear) {
              wasNear = false;
              closeModal();
            }
          }
        }, 250);
      })();

      // =========================================================
      // 8. مجسم تقني الأشعة (حاوية اللاعب + نموذج ثلاثي الأبعاد)
      // =========================================================
      const player = new THREE.Group();
      player.position.set(0, 0, 1.8);
      scene.add(player);

      // مجسم احتياطي فوري ريثما يتم تحميل نموذج GLB
      const fallbackGroup = new THREE.Group();
      const bodyMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.24, 0.26, 1.1, 16),
        new THREE.MeshStandardMaterial({ color: 0x0284c7, roughness: 0.35 })
      );
      bodyMesh.position.y = 0.85;
      bodyMesh.castShadow = true;
      fallbackGroup.add(bodyMesh);

      const headMesh = new THREE.Mesh(
        new THREE.SphereGeometry(0.2, 16, 16),
        new THREE.MeshStandardMaterial({ color: 0xfde68a, roughness: 0.4 })
      );
      headMesh.position.y = 1.62;
      headMesh.castShadow = true;
      fallbackGroup.add(headMesh);
      player.add(fallbackGroup);

      let mixer = null;
      let walkAction = null;
      let idleAction = null;

      if (typeof THREE.GLTFLoader === 'function') {
        const gltfLoader = new THREE.GLTFLoader();
        const technicianModelURL = 'https://threejs.org/examples/models/gltf/Soldier.glb';

        gltfLoader.load(
          technicianModelURL,
          function (gltf) {
            const realisticTechnician = gltf.scene;
            realisticTechnician.scale.set(1.05, 1.05, 1.05);
            realisticTechnician.rotation.y = Math.PI;

            realisticTechnician.traverse(function (child) {
              if (child.isMesh) {
                child.castShadow = true;
                child.receiveShadow = true;
              }
            });

            fallbackGroup.visible = false;
            player.add(realisticTechnician);

            mixer = new THREE.AnimationMixer(realisticTechnician);
            if (gltf.animations && gltf.animations.length > 0) {
              idleAction = mixer.clipAction(gltf.animations[0]);
              idleAction.play();
              if (gltf.animations.length > 3) {
                walkAction = mixer.clipAction(gltf.animations[3]);
              } else if (gltf.animations.length > 1) {
                walkAction = mixer.clipAction(gltf.animations[1]);
              }
            }
          },
          undefined,
          function () {
            // الإبقاء على المجسم الاحتياطي بسلاسة في حال تعذر التحميل
          }
        );
      }

      // =========================================================
      // 9. دالة تنظيف أي أجسام تصادم خفية وتحديث الأبواب والتصادم
      // =========================================================
      function removeGhostColliders() {
        for (let i = solidColliders.length - 1; i >= 0; i--) {
          const item = solidColliders[i];
          if (!item.mesh || !item.mesh.parent || !item.mesh.visible) {
            solidColliders.splice(i, 1);
            continue;
          }
          item.mesh.updateMatrixWorld(true);
          item.box.setFromObject(item.mesh);

          const size = new THREE.Vector3();
          item.box.getSize(size);
          if (size.x > 40 && size.z > 40) {
            solidColliders.splice(i, 1);
          }
        }
      }

      function update2026DoorsAndCollisions(playerMesh, playerRadius) {
        if (!playerMesh) return;
        const radius = playerRadius || 0.45;

        doubleModernDoors.forEach(function (doorPair) {
          const centerPos = new THREE.Vector3();
          doorPair.system.getWorldPosition(centerPos);

          const distPlayer = playerMesh.position.distanceTo(centerPos);
          const distPatient = (window.waitingPatientActor && window.waitingPatientActor.visible)
            ? window.waitingPatientActor.position.distanceTo(centerPos)
            : Infinity;
          const shouldOpen = Math.min(distPlayer, distPatient) < doorPair.triggerDistance;

          [doorPair.left, doorPair.right].forEach(function (leaf) {
            const targetX = shouldOpen ? leaf.openX : leaf.closedX;
            leaf.group.position.x += (targetX - leaf.group.position.x) * 0.14;

            leaf.collider.isOpen = Math.abs(leaf.group.position.x - leaf.openX) < 0.55;
            leaf.mesh.updateMatrixWorld(true);
            leaf.collider.box.setFromObject(leaf.mesh);
          });
        });

        const playerBox = new THREE.Box3(
          new THREE.Vector3(playerMesh.position.x - radius, 0, playerMesh.position.z - radius),
          new THREE.Vector3(playerMesh.position.x + radius, 1.9, playerMesh.position.z + radius)
        );

        solidColliders.forEach(function (item) {
          if (item.isDoor && item.isOpen) return;

          item.box.setFromObject(item.mesh);

          if (playerBox.intersectsBox(item.box)) {
            const wallCenter = new THREE.Vector3();
            item.box.getCenter(wallCenter);

            const overlapX = Math.min(playerBox.max.x - item.box.min.x, item.box.max.x - playerBox.min.x);
            const overlapZ = Math.min(playerBox.max.z - item.box.min.z, item.box.max.z - playerBox.min.z);

            if (overlapX < overlapZ) {
              playerMesh.position.x += playerMesh.position.x > wallCenter.x ? overlapX : -overlapX;
            } else {
              playerMesh.position.z += playerMesh.position.z > wallCenter.z ? overlapZ : -overlapZ;
            }
          }
        });
      }

      // =========================================================
      // 10. حالة التحكم وعصي اللمس والأزرار
      // =========================================================
      const simState = {
        moveVec: { x: 0, y: 0 },
        camVec: { x: 0, y: 0 },
        camYaw: 0,
        camPitch: 0.32,
        firstPerson: false,
        keys: {}
      };

      const roomBadge = document.getElementById('room-badge');
      const navButtons = [
        document.getElementById('btn-room-xray'),
        document.getElementById('btn-room-ct'),
        document.getElementById('btn-room-waiting'),
        document.getElementById('btn-room-exterior')
      ];

      function setActiveButton(activeBtn) {
        navButtons.forEach(function (btn) {
          if (btn) btn.classList.remove('active');
        });
        if (activeBtn) activeBtn.classList.add('active');
      }

      document.getElementById('btn-room-xray').addEventListener('click', function () {
        player.position.set(0, 0, -7.2);
        simState.camYaw = 0;
        setActiveButton(this);
        if (roomBadge) roomBadge.textContent = 'الموقع: غرفة X-Ray';
      });

      document.getElementById('btn-room-ct').addEventListener('click', function () {
        player.position.set(11, 0, -7.2);
        simState.camYaw = 0;
        setActiveButton(this);
        if (roomBadge) roomBadge.textContent = 'الموقع: غرفة CT';
      });

      document.getElementById('btn-room-waiting').addEventListener('click', function () {
        player.position.set(4.3, 0, 3.5);
        simState.camYaw = Math.PI;
        setActiveButton(this);
        if (roomBadge) roomBadge.textContent = 'الموقع: صالة الانتظار';
      });

      document.getElementById('btn-room-exterior').addEventListener('click', function () {
        player.position.set(4.3, 0, 24.2);
        simState.camYaw = 0;
        simState.camPitch = 0.22;
        setActiveButton(this);
        if (roomBadge) roomBadge.textContent = 'الموقع: الساحة الخارجية (Tech X-Ray)';
      });

      document.getElementById('btn-cam-mode').addEventListener('click', function () {
        simState.firstPerson = !simState.firstPerson;
        this.textContent = simState.firstPerson ? '👁️ 1st Person' : '🎥 3rd 360°';
      });

      window.unstuckPlayer = function () {
        player.position.set(0, 0, 1.8);
        simState.camYaw = 0;
        if (roomBadge) roomBadge.textContent = 'الموقع: الممر الرئيسي';
      };

      document.getElementById('btn-unstuck').addEventListener('click', window.unstuckPlayer);

      function bindVirtualStick(baseEl, knobEl, onMove, labelEl) {
        if (!baseEl || !knobEl) return;
        let activeId = null;
        const maxRadius = 38;

        function updateStick(clientX, clientY) {
          const rect = baseEl.getBoundingClientRect();
          const cx = rect.left + rect.width / 2;
          const cy = rect.top + rect.height / 2;
          let dx = clientX - cx;
          let dy = clientY - cy;
          const dist = Math.hypot(dx, dy);

          if (dist > maxRadius) {
            dx = (dx / dist) * maxRadius;
            dy = (dy / dist) * maxRadius;
          }

          knobEl.style.transform = 'translate(' + dx + 'px, ' + dy + 'px)';
          const nx = dx / maxRadius;
          const ny = dy / maxRadius;
          onMove(nx, ny);

          if (labelEl) {
            const pct = Math.round(Math.min(100, Math.hypot(nx, ny) * 100));
            labelEl.textContent = 'MOVE ' + pct + '%';
          }
        }

        function resetStick() {
          activeId = null;
          knobEl.style.transform = 'translate(0px, 0px)';
          onMove(0, 0);
          if (labelEl) labelEl.textContent = 'MOVE 0%';
        }

        baseEl.addEventListener('pointerdown', function (e) {
          activeId = e.pointerId;
          try {
            baseEl.setPointerCapture(e.pointerId);
          } catch (err) {}
          updateStick(e.clientX, e.clientY);
        });

        baseEl.addEventListener('pointermove', function (e) {
          if (e.pointerId !== activeId) return;
          updateStick(e.clientX, e.clientY);
        });

        baseEl.addEventListener('pointerup', function (e) {
          if (e.pointerId === activeId) resetStick();
        });

        baseEl.addEventListener('pointercancel', function (e) {
          if (e.pointerId === activeId) resetStick();
        });
      }

      bindVirtualStick(
        document.getElementById('move-base'),
        document.getElementById('move-knob'),
        function (nx, ny) {
          simState.moveVec.x = nx;
          simState.moveVec.y = ny;
        },
        document.getElementById('move-label')
      );

      bindVirtualStick(
        document.getElementById('cam-base'),
        document.getElementById('cam-knob'),
        function (nx, ny) {
          simState.camVec.x = nx;
          simState.camVec.y = ny;
        }
      );

      // سحب الكاميرا بالماوس أو اللمس مباشرة على الشاشة
      let isDraggingScreen = false;
      let lastScreenX = 0;
      let lastScreenY = 0;

      canvas.addEventListener('pointerdown', function (e) {
        isDraggingScreen = true;
        lastScreenX = e.clientX;
        lastScreenY = e.clientY;
      });

      window.addEventListener('pointermove', function (e) {
        if (!isDraggingScreen) return;
        const dx = e.clientX - lastScreenX;
        const dy = e.clientY - lastScreenY;
        lastScreenX = e.clientX;
        lastScreenY = e.clientY;
        simState.camYaw -= dx * 0.0065;
        simState.camPitch = Math.max(0.08, Math.min(0.85, simState.camPitch + dy * 0.0045));
      });

      window.addEventListener('pointerup', function () {
        isDraggingScreen = false;
      });

      window.addEventListener('keydown', function (e) {
        simState.keys[e.code] = true;
      });

      window.addEventListener('keyup', function (e) {
        simState.keys[e.code] = false;
      });

      // =========================================================
      // 11. التشغيل النهائي وحلقة الريندر
      // =========================================================
      scene.updateMatrixWorld(true);
      removeGhostColliders();
      setTimeout(removeGhostColliders, 1000);

      window.addEventListener('resize', updateRendererSize);

      const safeClock = new THREE.Clock();
      let isWalking = false;

      function animate() {
        requestAnimationFrame(animate);

        const delta = Math.min(safeClock.getDelta(), 0.05);

        simState.camYaw -= simState.camVec.x * 2.2 * delta;
        if (simState.keys['ArrowLeft']) simState.camYaw += 2.0 * delta;
        if (simState.keys['ArrowRight']) simState.camYaw -= 2.0 * delta;

        simState.camPitch = Math.max(0.08, Math.min(0.85, simState.camPitch + simState.camVec.y * 1.4 * delta));

        let mx = simState.moveVec.x;
        let my = simState.moveVec.y;
        if (simState.keys['KeyW'] || simState.keys['ArrowUp']) my -= 1;
        if (simState.keys['KeyS'] || simState.keys['ArrowDown']) my += 1;
        if (simState.keys['KeyA']) mx -= 1;
        if (simState.keys['KeyD']) mx += 1;

        const mag = Math.hypot(mx, my);
        if (mag > 0.05) {
          const nx = mx / Math.max(1, mag);
          const ny = my / Math.max(1, mag);
          const speed = 4.6 * Math.min(1, mag);

          const sinY = Math.sin(simState.camYaw);
          const cosY = Math.cos(simState.camYaw);
          const moveX = (nx * cosY + ny * sinY) * speed * delta;
          const moveZ = (-nx * sinY + ny * cosY) * speed * delta;

          player.position.x += moveX;
          player.position.z += moveZ;
          player.rotation.y = Math.atan2(moveX, moveZ);

          if (!isWalking && walkAction && idleAction) {
            idleAction.fadeOut(0.2);
            walkAction.reset().fadeIn(0.2).play();
            isWalking = true;
          }
        } else if (isWalking && walkAction && idleAction) {
          walkAction.fadeOut(0.2);
          idleAction.reset().fadeIn(0.2).play();
          isWalking = false;
        }

        if (mixer) mixer.update(delta);
        if (ctSim.isScanning && ctSim.innerRing) {
          ctSim.innerRing.rotation.z += 5.5 * delta;
        }
        update2026DoorsAndCollisions(player, 0.45);

        if (simState.firstPerson) {
          player.visible = false;
          camera.position.set(player.position.x, 1.68, player.position.z);
          const lookX = player.position.x - Math.sin(simState.camYaw) * 5;
          const lookZ = player.position.z - Math.cos(simState.camYaw) * 5;
          camera.lookAt(lookX, 1.65 - (simState.camPitch - 0.32) * 2.5, lookZ);
        } else {
          player.visible = true;
          const camDist = 4.6;
          const camHeight = 1.6 + Math.sin(simState.camPitch) * 2.8;
          const horizDist = Math.cos(simState.camPitch) * camDist;

          camera.position.set(
            player.position.x + Math.sin(simState.camYaw) * horizDist,
            camHeight,
            player.position.z + Math.cos(simState.camYaw) * horizDist
          );
          camera.lookAt(player.position.x, 1.35, player.position.z);
        }

        renderer.render(scene, camera);
      }

      updateRendererSize();
      animate();

      // حماية المحاكاة من التوقف المفاجئ أو أخطاء الحساب (NaN)
      window.addEventListener('error', function (e) {
        e.preventDefault();
        return true;
      });

      window.addEventListener('unhandledrejection', function (e) {
        e.preventDefault();
      });

      setInterval(function () {
        if (camera && Number.isNaN(camera.position.x)) {
          camera.position.set(0, 3.2, 6.5);
        }
        if (player && player.position && Number.isNaN(player.position.x)) {
          player.position.set(0, 0, 1.8);
        }
      }, 3000);
    })();
  </script>
</body>
</html>
