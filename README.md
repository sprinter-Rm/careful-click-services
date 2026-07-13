<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>Careful Click Services | Professional Cleaning</title>
    <!-- Google Fonts + Font Awesome 6 -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700;14..32,800;14..32,900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
            color: #0f172a;
            line-height: 1.5;
            scroll-behavior: smooth;
        }

        /* ===== LIVELY MOVING BACKGROUND ===== */
        .moving-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            background: linear-gradient(135deg, #e0f2fe 0%, #d9f9ec 25%, #fce7f3 50%, #e0f2fe 75%, #d9f9ec 100%);
            background-size: 300% 300%;
            animation: slowDrift 20s ease infinite;
        }

        @keyframes slowDrift {
            0% { background-position: 0% 0%; }
            33% { background-position: 100% 0%; }
            66% { background-position: 100% 100%; }
            100% { background-position: 0% 0%; }
        }

        /* Floating shapes - more colorful and lively */
        .floating-shapes {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
            overflow: hidden;
        }

        .floating-shapes span {
            position: absolute;
            display: block;
            border-radius: 50%;
            animation: floatMove 25s linear infinite;
            backdrop-filter: blur(2px);
        }

        .floating-shapes span:nth-child(odd) {
            background: rgba(59, 130, 246, 0.1);
        }
        .floating-shapes span:nth-child(even) {
            background: rgba(236, 72, 153, 0.08);
        }
        .floating-shapes span:nth-child(3n) {
            background: rgba(16, 185, 129, 0.08);
        }
        .floating-shapes span:nth-child(5n) {
            background: rgba(251, 191, 36, 0.07);
        }

        @keyframes floatMove {
            0% {
                transform: translateY(100vh) rotate(0deg) scale(0.8);
                opacity: 0.7;
            }
            50% {
                opacity: 0.9;
                transform: translateY(50vh) rotate(180deg) scale(1.1);
            }
            100% {
                transform: translateY(-20vh) rotate(360deg) scale(0.8);
                opacity: 0.4;
            }
        }

        /* Bubbles that rise slowly - extra liveliness */
        .bubbles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
            overflow: hidden;
        }

        .bubbles span {
            position: absolute;
            bottom: -80px;
            display: block;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.15);
            animation: bubbleRise 18s linear infinite;
            box-shadow: inset 0 0 20px rgba(255,255,255,0.2);
        }

        .bubbles span:nth-child(1) { left: 10%; width: 30px; height: 30px; animation-delay: 0s; animation-duration: 22s; }
        .bubbles span:nth-child(2) { left: 20%; width: 15px; height: 15px; animation-delay: 3s; animation-duration: 16s; }
        .bubbles span:nth-child(3) { left: 35%; width: 40px; height: 40px; animation-delay: 5s; animation-duration: 20s; }
        .bubbles span:nth-child(4) { left: 50%; width: 25px; height: 25px; animation-delay: 2s; animation-duration: 19s; }
        .bubbles span:nth-child(5) { left: 65%; width: 35px; height: 35px; animation-delay: 7s; animation-duration: 17s; }
        .bubbles span:nth-child(6) { left: 78%; width: 18px; height: 18px; animation-delay: 4s; animation-duration: 21s; }
        .bubbles span:nth-child(7) { left: 88%; width: 28px; height: 28px; animation-delay: 6s; animation-duration: 23s; }
        .bubbles span:nth-child(8) { left: 45%; width: 12px; height: 12px; animation-delay: 8s; animation-duration: 15s; }

        @keyframes bubbleRise {
            0% {
                transform: translateY(0) rotate(0deg) scale(0.5);
                opacity: 0.3;
            }
            50% {
                opacity: 0.6;
                transform: translateY(-50vh) rotate(180deg) scale(1.2);
            }
            100% {
                transform: translateY(-110vh) rotate(360deg) scale(0.8);
                opacity: 0;
            }
        }

        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* ===== LOGO STYLES ===== */
        .logo-wrapper {
            display: flex;
            align-items: center;
            gap: 16px;
            text-decoration: none;
        }

        .logo-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #0f5b3a, #1a8a5a);
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 28px;
            font-weight: 900;
            box-shadow: 0 8px 20px rgba(15, 91, 58, 0.3);
            position: relative;
            overflow: hidden;
            transition: transform 0.3s;
            flex-shrink: 0;
        }

        .logo-icon:hover {
            transform: scale(1.05);
        }

        .logo-icon::after {
            content: '';
            position: absolute;
            top: -50%;
            right: -50%;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.15), transparent);
            transform: rotate(45deg);
        }

        .logo-icon .fa-broom {
            position: relative;
            z-index: 1;
        }

        .logo-text {
            display: flex;
            flex-direction: column;
            line-height: 1.1;
        }

        .logo-text .brand-name {
            font-size: 1.6rem;
            font-weight: 900;
            background: linear-gradient(135deg, #0f3b5f, #1e7b4b);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
        }

        .logo-text .brand-slogan {
            font-size: 0.7rem;
            font-weight: 600;
            color: #2d6a4f;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .logo-text .brand-tag {
            font-size: 0.55rem;
            color: #64748b;
            letter-spacing: 1px;
            font-weight: 400;
        }

        /* Navbar */
        .navbar {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            padding: 24px 0;
            gap: 20px;
        }

        .nav-links {
            display: flex;
            flex-wrap: wrap;
            gap: 28px;
            list-style: none;
            align-items: center;
        }

        .nav-links a {
            text-decoration: none;
            font-weight: 600;
            color: #1e293b;
            transition: 0.2s;
            font-size: 0.95rem;
        }

        .nav-links a:hover {
            color: #0d9488;
        }

        .nav-links .btn-small {
            background: #0f5b3a;
            color: white !important;
            padding: 10px 24px;
            border-radius: 60px;
            font-weight: 700;
        }

        .nav-links .btn-small:hover {
            background: #0b4a2f;
            color: white !important;
        }

        /* Hero */
        .hero {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 40px;
            padding: 40px 0 60px;
        }

        .hero-content {
            flex: 1;
        }

        .hero-content h2 {
            font-size: 3.2rem;
            font-weight: 800;
            line-height: 1.2;
            margin-bottom: 20px;
            color: #0c4e6e;
        }

        .hero-content h2 .highlight {
            color: #1a8a5a;
            position: relative;
        }

        .hero-content h2 .highlight::after {
            content: '';
            position: absolute;
            bottom: 4px;
            left: 0;
            right: 0;
            height: 8px;
            background: rgba(26, 138, 90, 0.2);
            border-radius: 4px;
        }

        .hero-content p {
            font-size: 1.2rem;
            color: #334155;
            max-width: 550px;
            margin-bottom: 30px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            background: #0f5b3a;
            color: white;
            padding: 14px 32px;
            border-radius: 60px;
            font-weight: 700;
            text-decoration: none;
            transition: all 0.3s;
            box-shadow: 0 10px 20px -5px rgba(15, 91, 58, 0.3);
            border: none;
            cursor: pointer;
        }

        .btn i {
            font-size: 1.2rem;
        }

        .btn:hover {
            background: #0b4a2f;
            transform: translateY(-3px);
            box-shadow: 0 20px 25px -12px rgba(15, 91, 58, 0.4);
        }

        .btn-outline {
            background: transparent;
            color: #0f5b3a;
            box-shadow: none;
            border: 2px solid #0f5b3a;
        }

        .btn-outline:hover {
            background: #0f5b3a;
            color: white;
        }

        .hero-image {
            flex: 0.8;
            background: #eef2ff;
            border-radius: 32px;
            padding: 12px;
            box-shadow: 0 20px 35px -12px rgba(0,0,0,0.1);
        }

        .hero-image img {
            width: 100%;
            border-radius: 24px;
            object-fit: cover;
            aspect-ratio: 4/3;
            background: #cbd5e1;
        }

        /* Section common */
        section {
            padding: 70px 0;
            border-bottom: 1px solid rgba(226, 232, 240, 0.5);
        }

        .section-title {
            font-size: 2.2rem;
            font-weight: 800;
            margin-bottom: 16px;
            color: #1a3e50;
            position: relative;
            display: inline-block;
        }

        .section-title .accent {
            color: #1a8a5a;
        }

        .section-desc {
            font-size: 1rem;
            color: #475569;
            margin-bottom: 48px;
            max-width: 700px;
        }

        /* Mission Vision */
        .mission-vision {
            display: flex;
            flex-wrap: wrap;
            gap: 40px;
            margin-bottom: 20px;
        }

        .card {
            flex: 1;
            background: rgba(255,255,255,0.85);
            backdrop-filter: blur(4px);
            padding: 32px 28px;
            border-radius: 32px;
            box-shadow: 0 12px 30px rgba(0,0,0,0.05);
            transition: all 0.25s;
            border: 1px solid rgba(255,255,255,0.7);
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.08);
        }

        .card i {
            font-size: 2.8rem;
            color: #1e7b4b;
            margin-bottom: 20px;
        }

        .card h3 {
            font-size: 1.8rem;
            margin-bottom: 16px;
            font-weight: 700;
        }

        .card p {
            color: #2d3a4a;
            line-height: 1.6;
        }

        /* Registration Badge */
        .reg-badge {
            background: linear-gradient(135deg, #f0fdf4, #dcfce7);
            border: 1px solid #86efac;
            border-radius: 16px;
            padding: 16px 24px;
            display: inline-flex;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
            margin-top: 12px;
        }

        .reg-badge i {
            color: #16a34a;
            font-size: 1.5rem;
        }

        .reg-badge .reg-text {
            font-size: 0.85rem;
            color: #166534;
        }

        .reg-badge .reg-text strong {
            font-weight: 700;
        }

        /* ===== SERVICES WITH LIVELY BACKGROUND ===== */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 35px;
            margin-top: 20px;
        }

        .service-item {
            background: linear-gradient(145deg, rgba(255,255,255,0.95), rgba(248, 250, 252, 0.9));
            backdrop-filter: blur(4px);
            padding: 30px 20px 20px;
            text-align: center;
            border-radius: 28px;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            box-shadow: 0 8px 30px rgba(0,0,0,0.04);
            border: 2px solid rgba(255,255,255,0.6);
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        /* Animated gradient border on hover */
        .service-item::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            border-radius: 30px;
            background: linear-gradient(135deg, #1a8a5a, #0d9488, #06b6d4, #1a8a5a);
            background-size: 300% 300%;
            opacity: 0;
            transition: opacity 0.5s ease;
            z-index: -1;
            animation: borderGlow 4s ease infinite;
        }

        @keyframes borderGlow {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .service-item:hover::before {
            opacity: 1;
        }

        /* Inner card content with background */
        .service-item .service-content {
            background: rgba(255,255,255,0.9);
            backdrop-filter: blur(8px);
            border-radius: 24px;
            padding: 24px 16px 16px;
            position: relative;
            z-index: 1;
            transition: all 0.3s;
        }

        .service-item:hover .service-content {
            background: rgba(255,255,255,0.95);
        }

        .service-item i {
            font-size: 2.8rem;
            background: linear-gradient(135deg, #e6f7f0, #d1fae5);
            padding: 18px;
            border-radius: 60px;
            color: #1e7b4b;
            margin-bottom: 20px;
            transition: all 0.4s;
            display: inline-block;
            position: relative;
            z-index: 1;
        }

        .service-item:hover i {
            background: linear-gradient(135deg, #1a8a5a, #0d9488);
            color: white;
            transform: rotate(-8deg) scale(1.15);
            box-shadow: 0 12px 30px rgba(26, 138, 90, 0.3);
        }

        .service-item h4 {
            font-size: 1.5rem;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            color: #0c4e6e;
            transition: color 0.3s;
        }

        .service-item:hover h4 {
            color: #1a8a5a;
        }

        .service-item p {
            color: #4a5a6e;
            position: relative;
            z-index: 1;
            font-size: 0.95rem;
            line-height: 1.6;
        }

        .service-item .service-image {
            margin-top: 16px;
            border-radius: 16px;
            overflow: hidden;
            position: relative;
            z-index: 1;
            background: #f1f5f9;
            aspect-ratio: 16/10;
            transition: all 0.3s;
            border: 2px solid #e2e8f0;
        }

        .service-item .service-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
            display: block;
        }

        .service-item:hover .service-image img {
            transform: scale(1.05);
        }

        .service-item .service-image .placeholder-text {
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100%;
            color: #94a3b8;
            font-size: 0.85rem;
            background: linear-gradient(135deg, #f1f5f9, #e2e8f0);
            flex-direction: column;
            gap: 8px;
        }

        .service-item .service-image .placeholder-text i {
            font-size: 2rem;
            background: none;
            padding: 0;
            margin: 0;
            color: #94a3b8;
        }

        .service-item:hover .service-image {
            border-color: #1a8a5a;
            box-shadow: 0 8px 25px rgba(26, 138, 90, 0.15);
        }

        /* Click hint */
        .service-item .click-hint {
            font-size: 0.7rem;
            color: #94a3b8;
            margin-top: 12px;
            opacity: 0;
            transition: opacity 0.3s;
            position: relative;
            z-index: 1;
            letter-spacing: 0.5px;
        }

        .service-item:hover .click-hint {
            opacity: 1;
        }

        /* ===== IMAGE ZOOM MODAL ===== */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.85);
            backdrop-filter: blur(12px);
            z-index: 9999;
            justify-content: center;
            align-items: center;
            padding: 40px;
            animation: fadeIn 0.3s ease;
        }

        .modal-overlay.active {
            display: flex;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }

        .modal-content {
            background: white;
            border-radius: 32px;
            max-width: 700px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            padding: 32px;
            position: relative;
            box-shadow: 0 40px 80px rgba(0,0,0,0.5);
        }

        .modal-close {
            position: absolute;
            top: 16px;
            right: 20px;
            font-size: 2rem;
            color: #1e293b;
            cursor: pointer;
            background: none;
            border: none;
            transition: transform 0.2s;
            z-index: 10;
        }

        .modal-close:hover {
            transform: rotate(90deg);
            color: #dc2626;
        }

        .modal-content h3 {
            font-size: 1.8rem;
            margin-bottom: 8px;
            color: #0c4e6e;
        }

        .modal-content .service-tag {
            display: inline-block;
            background: #e6f7f0;
            color: #1a8a5a;
            padding: 4px 16px;
            border-radius: 60px;
            font-size: 0.8rem;
            font-weight: 600;
            margin-bottom: 20px;
        }

        .modal-image-display {
            border-radius: 20px;
            overflow: hidden;
            background: #f1f5f9;
            margin: 16px 0;
            position: relative;
        }

        .modal-image-display img {
            width: 100%;
            max-height: 400px;
            object-fit: contain;
            display: block;
        }

        .modal-image-display .no-image {
            padding: 60px 20px;
            text-align: center;
            color: #94a3b8;
        }

        .modal-image-display .no-image i {
            font-size: 3rem;
            margin-bottom: 12px;
            color: #cbd5e1;
        }

        .modal-upload-instruction {
            background: #f1f5f9;
            padding: 16px 20px;
            border-radius: 16px;
            margin-top: 16px;
            font-size: 0.9rem;
            color: #475569;
            display: flex;
            align-items: center;
            gap: 12px;
            border-left: 4px solid #1a8a5a;
        }

        .modal-upload-instruction i {
            color: #1a8a5a;
            font-size: 1.2rem;
        }

        /* Contact */
        .contact-wrapper {
            display: flex;
            flex-wrap: wrap;
            gap: 40px;
            margin-top: 30px;
        }

        .contact-info {
            flex: 1.2;
            background: rgba(255,255,255,0.9);
            backdrop-filter: blur(4px);
            padding: 32px;
            border-radius: 32px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.05);
        }

        .contact-info .info-row {
            display: flex;
            align-items: flex-start;
            gap: 16px;
            margin-bottom: 28px;
            flex-wrap: wrap;
        }

        .info-row i {
            width: 44px;
            height: 44px;
            background: #e9f5ef;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            color: #1e7b4b;
            font-size: 1.3rem;
            flex-shrink: 0;
            margin-top: 2px;
            transition: all 0.3s;
        }

        .info-row a {
            text-decoration: none;
            color: inherit;
            display: flex;
            align-items: flex-start;
            gap: 16px;
            flex: 1;
        }

        .info-row a:hover i {
            background: #1a8a5a;
            color: white;
            transform: scale(1.1);
        }

        .info-row a:hover .sub {
            color: #1a8a5a;
        }

        .info-row div strong {
            display: block;
            font-size: 1.1rem;
        }

        .info-row div .sub {
            color: #64748b;
            font-size: 0.9rem;
            transition: color 0.2s;
        }

        .hours {
            margin-top: 20px;
            background: #f1f5f9;
            padding: 20px;
            border-radius: 24px;
        }

        .map-container {
            flex: 1.2;
            border-radius: 32px;
            overflow: hidden;
            box-shadow: 0 12px 30px rgba(0,0,0,0.1);
            min-height: 320px;
            background: #e2e8f0;
        }

        .map-container a {
            display: block;
            width: 100%;
            height: 100%;
            min-height: 320px;
        }

        iframe {
            width: 100%;
            height: 100%;
            min-height: 320px;
            border: 0;
            pointer-events: auto;
        }

        .contact-form {
            margin-top: 50px;
            background: rgba(255,255,255,0.9);
            backdrop-filter: blur(4px);
            padding: 32px;
            border-radius: 32px;
        }

        .form-row {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 20px;
        }

        .form-group {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 8px;
            min-width: 200px;
        }

        .form-group label {
            font-weight: 600;
            font-size: 0.9rem;
            color: #1e293b;
        }

        .form-group input, .form-group select, .form-group textarea {
            padding: 14px 18px;
            border: 1px solid #cbd5e1;
            border-radius: 44px;
            font-family: inherit;
            font-size: 1rem;
            background: white;
            transition: border 0.2s;
        }

        .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
            outline: none;
            border-color: #1a8a5a;
            box-shadow: 0 0 0 4px rgba(26, 138, 90, 0.1);
        }

        .form-group textarea {
            border-radius: 24px;
            resize: vertical;
        }

        .form-group .other-service-input {
            display: none;
            margin-top: 8px;
        }

        .form-group .other-service-input.active {
            display: block;
        }

        button[type="submit"] {
            background: #0f5b3a;
            border: none;
            padding: 14px 36px;
            border-radius: 48px;
            font-weight: 700;
            color: white;
            cursor: pointer;
            transition: 0.2s;
            font-size: 1rem;
        }

        button[type="submit"]:hover {
            background: #0b4a2f;
        }

        /* Footer */
        footer {
            padding: 40px 0 30px;
            text-align: center;
            color: #475569;
        }

        footer .footer-links {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 24px;
            margin: 16px 0;
        }

        footer .footer-links a {
            color: #475569;
            text-decoration: none;
            transition: 0.2s;
        }

        footer .footer-links a:hover {
            color: #1a8a5a;
        }

        .footer-reg {
            font-size: 0.8rem;
            color: #94a3b8;
            margin-top: 12px;
        }

        /* Responsive */
        @media (max-width: 767px) {
            .navbar {
                flex-direction: column;
                text-align: center;
            }
            .nav-links {
                justify-content: center;
                gap: 16px;
            }
            .hero-content h2 {
                font-size: 2.3rem;
            }
            .section-title {
                font-size: 1.9rem;
            }
            .card {
                padding: 24px;
            }
            .contact-wrapper {
                flex-direction: column;
            }
            .hero {
                flex-direction: column-reverse;
            }
            .logo-text .brand-name {
                font-size: 1.3rem;
            }
            .logo-icon {
                width: 50px;
                height: 50px;
                font-size: 22px;
            }
            .services-grid {
                grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
                gap: 24px;
            }
            .service-item .service-content {
                padding: 16px 12px;
            }
            .modal-content {
                padding: 20px;
                margin: 16px;
            }
        }

        @media (max-width: 480px) {
            .container {
                padding: 0 18px;
            }
            .btn {
                padding: 12px 22px;
            }
            .services-grid {
                gap: 18px;
                grid-template-columns: 1fr;
            }
            .reg-badge {
                padding: 12px 16px;
                font-size: 0.8rem;
            }
            .service-item h4 {
                font-size: 1.2rem;
            }
            .service-item .service-image {
                aspect-ratio: 16/9;
            }
        }

        @media (max-width: 900px) and (orientation: landscape) {
            .hero {
                padding: 20px 0;
            }
            section {
                padding: 50px 0;
            }
            .services-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>

<!-- ===== LIVELY BACKGROUND LAYERS ===== -->
<div class="moving-bg"></div>
<div class="floating-shapes" id="floatingShapes"></div>
<div class="bubbles" id="bubbles"></div>

<main>
    <div class="container">
        <!-- Navigation -->
        <nav class="navbar">
            <a href="#home" class="logo-wrapper">
                <div class="logo-icon">
                    <i class="fas fa-broom"></i>
                </div>
                <div class="logo-text">
                    <span class="brand-name">CAREFUL CLICK SERVICES</span>
                    <span class="brand-slogan">NO MORE RUSH. ALWAYS READY FOR VISITORS</span>
                    <span class="brand-tag">BN-MJS73QQZ · Est. 2026</span>
                </div>
            </a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#mission-vision">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
                <li><a href="#contact" class="btn-small"><i class="fas fa-calendar-check"></i> Book Now</a></li>
            </ul>
        </nav>

        <!-- Hero -->
        <div id="home">
            <div class="hero">
                <div class="hero-content">
                    <h2>Say everything <br>with a <span class="highlight">clean space.</span></h2>
                    <p>We are a cleaning company who offers a variety of services among which are, carpet cleaning, general cleaning, office cleaning, and much more.</p>
                    <div style="display: flex; flex-wrap: wrap; gap: 16px;">
                        <a href="#contact" class="btn">Request Appointment <i class="fas fa-arrow-right"></i></a>
                        <a href="#services" class="btn btn-outline">Our Services</a>
                    </div>
                    <div class="reg-badge">
                        <i class="fas fa-certificate"></i>
                        <span class="reg-text">
                            <strong>Registered Business</strong> · BN-MJS73QQZ · 
                            Godfrey Mutwiri Kinyuru · Est. 29 April 2026
                        </span>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="https://placehold.co/600x400/DFF2EB/2D6A4F?text=Careful+Click+Cleaning+Team" alt="Careful Click Services cleaning team">
                </div>
            </div>
        </div>

        <!-- Mission + Vision -->
        <section id="mission-vision">
            <div class="mission-vision">
                <div class="card">
                    <i class="fas fa-bullseye"></i>
                    <h3>Our Mission</h3>
                    <p>To deliver impeccable cleaning solutions with attention to every click, ensuring healthy, spotless environments for homes and businesses. We combine eco-friendly methods, reliability, and professionalism to create spaces where people thrive.</p>
                </div>
                <div class="card">
                    <i class="fas fa-eye"></i>
                    <h3>Our Vision</h3>
                    <p>To become Kenya's most trusted and innovative cleaning partner, redefining hygiene standards through technology and care. We envision a future where every surface radiates freshness, and every client experiences five-star service.</p>
                </div>
            </div>
        </section>

        <!-- Services with Image Placeholders -->
        <section id="services">
            <h2 class="section-title">✨ Premium <span class="accent">Services</span></h2>
            <p class="section-desc">From deep carpet extractions to daily office sanitization — we tailor every visit to your needs. <strong>Click any service</strong> to view details.</p>
            <div class="services-grid" id="servicesGrid">
                <!-- Service 1 -->
                <div class="service-item" data-service="carpet-cleaning">
                    <div class="service-content">
                        <i class="fas fa-couch"></i>
                        <h4>Carpet Cleaning</h4>
                        <p>Steam extraction, stain removal, and deodorizing to revive your carpets.</p>
                        <div class="service-image">
                            <img src="https://placehold.co/400x250/E6F7F0/1A8A5A?text=Carpet+Cleaning" alt="Carpet Cleaning" onerror="this.style.display='none'">
                            <div class="placeholder-text">
                                <i class="fas fa-image"></i>
                                <span>Replace with your image</span>
                            </div>
                        </div>
                        <div class="click-hint"><i class="fas fa-search-plus"></i> Click to view</div>
                    </div>
                </div>

                <!-- Service 2 -->
                <div class="service-item" data-service="office-cleaning">
                    <div class="service-content">
                        <i class="fas fa-building"></i>
                        <h4>Office Cleaning</h4>
                        <p>Desk sanitization, floor care, and common area refresh for productive workspaces.</p>
                        <div class="service-image">
                            <img src="https://placehold.co/400x250/E6F7F0/1A8A5A?text=Office+Cleaning" alt="Office Cleaning" onerror="this.style.display='none'">
                            <div class="placeholder-text">
                                <i class="fas fa-image"></i>
                                <span>Replace with your image</span>
                            </div>
                        </div>
                        <div class="click-hint"><i class="fas fa-search-plus"></i> Click to view</div>
                    </div>
                </div>

                <!-- Service 3 -->
                <div class="service-item" data-service="general-cleaning">
                    <div class="service-content">
                        <i class="fas fa-broom"></i>
                        <h4>General Cleaning</h4>
                        <p>Dusting, mopping, bathroom deep clean — regular home maintenance.</p>
                        <div class="service-image">
                            <img src="https://placehold.co/400x250/E6F7F0/1A8A5A?text=General+Cleaning" alt="General Cleaning" onerror="this.style.display='none'">
                            <div class="placeholder-text">
                                <i class="fas fa-image"></i>
                                <span>Replace with your image</span>
                            </div>
                        </div>
                        <div class="click-hint"><i class="fas fa-search-plus"></i> Click to view</div>
                    </div>
                </div>

                <!-- Service 4 -->
                <div class="service-item" data-service="post-construction">
                    <div class="service-content">
                        <i class="fas fa-wind"></i>
                        <h4>Post-Construction</h4>
                        <p>Heavy dust removal, debris cleanup, leaving your site move-in ready.</p>
                        <div class="service-image">
                            <img src="https://placehold.co/400x250/E6F7F0/1A8A5A?text=Post+Construction" alt="Post-Construction" onerror="this.style.display='none'">
                            <div class="placeholder-text">
                                <i class="fas fa-image"></i>
                                <span>Replace with your image</span>
                            </div>
                        </div>
                        <div class="click-hint"><i class="fas fa-search-plus"></i> Click to view</div>
                    </div>
                </div>

                <!-- Service 5 -->
                <div class="service-item" data-service="disinfection">
                    <div class="service-content">
                        <i class="fas fa-hand-sparkles"></i>
                        <h4>Disinfection</h4>
                        <p>Hospital-grade sanitization for clinics, schools, and high-traffic areas.</p>
                        <div class="service-image">
                            <img src="https://placehold.co/400x250/E6F7F0/1A8A5A?text=Disinfection" alt="Disinfection" onerror="this.style.display='none'">
                            <div class="placeholder-text">
                                <i class="fas fa-image"></i>
                                <span>Replace with your image</span>
                            </div>
                        </div>
                        <div class="click-hint"><i class="fas fa-search-plus"></i> Click to view</div>
                    </div>
                </div>

                <!-- Service 6 -->
                <div class="service-item" data-service="upholstery-rug">
                    <div class="service-content">
                        <i class="fas fa-tshirt"></i>
                        <h4>Upholstery & Rug</h4>
                        <p>Soft fabric cleaning, pet odor treatment, and allergy-friendly solutions.</p>
                        <div class="service-image">
                            <img src="https://placehold.co/400x250/E6F7F0/1A8A5A?text=Upholstery+%26+Rug" alt="Upholstery & Rug" onerror="this.style.display='none'">
                            <div class="placeholder-text">
                                <i class="fas fa-image"></i>
                                <span>Replace with your image</span>
                            </div>
                        </div>
                        <div class="click-hint"><i class="fas fa-search-plus"></i> Click to view</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Image View Modal (no upload, just view) -->
        <div class="modal-overlay" id="imageModal">
            <div class="modal-content">
                <button class="modal-close" id="modalClose">&times;</button>
                <h3 id="modalServiceTitle">Service Name</h3>
                <span class="service-tag" id="modalServiceTag">View service details</span>
                
                <div class="modal-image-display" id="modalImageDisplay">
                    <div class="no-image">
                        <i class="fas fa-image"></i>
                        <p>No image uploaded yet.<br><small>You can upload images directly to the website files.</small></p>
                    </div>
                </div>

                <div class="modal-upload-instruction">
                    <i class="fas fa-info-circle"></i>
                    <div>
                        <strong>To add your own images:</strong><br>
                        Replace the placeholder images in the service cards by editing the <code>src</code> attribute of the <code>&lt;img&gt;</code> tags in the HTML. Each service has a designated image slot.
                    </div>
                </div>
            </div>
        </div>

        <!-- Contact -->
        <section id="contact">
            <h2 class="section-title">🤝 Get in <span class="accent">Touch</span></h2>
            <p class="section-desc">We're just a message away — reach out for a free quote or schedule your next cleaning.</p>
            
            <div class="contact-wrapper">
                <div class="contact-info">
                    <div class="info-row">
                        <a href="tel:+254748881679">
                            <i class="fas fa-phone-alt"></i>
                            <div>
                                <strong>Phone / WhatsApp</strong>
                                <span class="sub">+254 748 881 679</span>
                            </div>
                        </a>
                    </div>
                    <div class="info-row">
                        <a href="mailto:info@carefulclickservices.co.ke">
                            <i class="fas fa-envelope"></i>
                            <div>
                                <strong>Email</strong>
                                <span class="sub">info@carefulclickservices.co.ke</span>
                            </div>
                        </a>
                    </div>
                    <div class="info-row">
                        <a href="https://wa.me/254748881679" target="_blank">
                            <i class="fab fa-whatsapp" style="color: #25D366;"></i>
                            <div>
                                <strong>WhatsApp</strong>
                                <span class="sub">Chat with us instantly</span>
                            </div>
                        </a>
                    </div>
                    <div class="info-row">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <strong>Physical Address</strong>
                            <span class="sub">4th Floor, Room 70A, 1st Building, Juja Road, Nairobi</span>
                            <span class="sub">Starehe District, Eastleigh · P.O. Box 00600-00600, Ngararoad</span>
                        </div>
                    </div>
                    <div class="info-row">
                        <i class="fas fa-id-card"></i>
                        <div>
                            <strong>Business Registration</strong>
                            <span class="sub">BN-MJS73QQZ · Godfrey Mutwiri Kinyuru</span>
                            <span class="sub">Registered: 29 April 2026</span>
                        </div>
                    </div>
                    <div class="hours">
                        <i class="far fa-clock" style="margin-right: 10px;"></i> <strong>Business Hours</strong><br>
                        Monday - Friday: 8:00am – 6:00pm <br>
                        Saturday: 9:00am – 4:00pm <br>
                        Sunday: Closed (emergency bookings available)
                    </div>
                </div>

                <div class="map-container">
                    <a href="https://maps.google.com/maps?q=Juja+Road+Nairobi+Kenya" target="_blank">
                        <iframe 
                            src="https://maps.google.com/maps?q=Juja+Road+Nairobi+Kenya&output=embed"
                            allowfullscreen=""
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </a>
                </div>
            </div>

            <div class="contact-form">
                <h3 style="margin-bottom: 28px; font-size: 1.7rem;"><i class="fas fa-pen"></i> Request a callback</h3>
                <form id="appointmentForm" action="#" method="post">
                    <div class="form-row">
                        <div class="form-group">
                            <label>Full Name *</label>
                            <input type="text" placeholder="Your name" required>
                        </div>
                        <div class="form-group">
                            <label>Email *</label>
                            <input type="email" placeholder="hello@example.com" required>
                        </div>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label>Phone Number</label>
                            <input type="tel" placeholder="+254 XXX XXX">
                        </div>
                        <div class="form-group" id="serviceSelectGroup">
                            <label>Service of interest</label>
                            <select id="serviceSelect">
                                <option value="carpet-cleaning">Carpet Cleaning</option>
                                <option value="office-cleaning">Office Cleaning</option>
                                <option value="general-cleaning">General Cleaning</option>
                                <option value="disinfection">Disinfection</option>
                                <option value="upholstery-rug">Upholstery & Rug</option>
                                <option value="post-construction">Post-Construction</option>
                                <option value="other">Other (please specify)</option>
                            </select>
                            <div class="other-service-input" id="otherServiceInput">
                                <input type="text" placeholder="Please specify your service need...">
                            </div>
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Message / Special requests</label>
                        <textarea rows="3" placeholder="Tell us about your space..."></textarea>
                    </div>
                    <button type="submit"><i class="fas fa-paper-plane"></i> Send Message</button>
                </form>
            </div>
        </section>

        <footer>
            <div class="logo-wrapper" style="justify-content: center; margin-bottom: 16px;">
                <div class="logo-icon" style="width: 44px; height: 44px; font-size: 18px;">
                    <i class="fas fa-broom"></i>
                </div>
                <div class="logo-text">
                    <span class="brand-name" style="font-size: 1.2rem;">CAREFUL CLICK SERVICES</span>
                    <span class="brand-slogan" style="font-size: 0.6rem;">NO MORE RUSH. ALWAYS READY FOR VISITORS</span>
                </div>
            </div>
            <div class="footer-links">
                <a href="#home">Home</a>
                <a href="#mission-vision">About</a>
                <a href="#services">Services</a>
                <a href="#contact">Contact</a>
            </div>
            <p style="margin-bottom: 8px;">
                <a href="https://wa.me/254748881679" target="_blank" style="color: #25D366; text-decoration: none;">
                    <i class="fab fa-whatsapp"></i> +254748881679
                </a> &nbsp;|&nbsp; 
                <a href="mailto:info@carefulclickservices.co.ke" style="color: #1a8a5a; text-decoration: none;">
                    <i class="fas fa-envelope"></i> info@carefulclickservices.co.ke
                </a>
            </p>
            <p>© 2026 Careful Click Services — Excellence, one click at a time.</p>
            <p class="footer-reg">Registered Business No. BN-MJS73QQZ · Godfrey Mutwiri Kinyuru · Nairobi, Kenya</p>
        </footer>
    </div>
</main>

<script>
    // ===== FLOATING SHAPES =====
    (function addMovingShapes() {
        const container = document.getElementById('floatingShapes');
        if(!container) return;
        const colors = ['rgba(59, 130, 246, 0.08)', 'rgba(236, 72, 153, 0.06)', 'rgba(16, 185, 129, 0.07)', 'rgba(251, 191, 36, 0.06)'];
        for(let i = 0; i < 30; i++) {
            const shape = document.createElement('span');
            const size = Math.floor(Math.random() * 80) + 15;
            shape.style.width = size + 'px';
            shape.style.height = size + 'px';
            shape.style.left = Math.random() * 100 + '%';
            shape.style.animationDelay = Math.random() * 25 + 's';
            shape.style.animationDuration = (Math.floor(Math.random() * 25) + 15) + 's';
            shape.style.background = colors[i % colors.length];
            container.appendChild(shape);
        }
    })();

    // ===== BUBBLES =====
    (function addBubbles() {
        const container = document.getElementById('bubbles');
        if(!container) return;
        for(let i = 0; i < 8; i++) {
            const bubble = document.createElement('span');
            const size = Math.floor(Math.random() * 35) + 12;
            const pos = Math.random() * 90 + 5;
            const delay = Math.random() * 12;
            const duration = Math.floor(Math.random() * 15) + 15;
            bubble.style.width = size + 'px';
            bubble.style.height = size + 'px';
            bubble.style.left = pos + '%';
            bubble.style.animationDelay = delay + 's';
            bubble.style.animationDuration = duration + 's';
            container.appendChild(bubble);
        }
    })();

    // ===== SERVICE MODAL (View Only - No Upload) =====
    const modal = document.getElementById('imageModal');
    const modalClose = document.getElementById('modalClose');
    const modalTitle = document.getElementById('modalServiceTitle');
    const modalTag = document.getElementById('modalServiceTag');
    const modalImageDisplay = document.getElementById('modalImageDisplay');
    let currentService = '';

    const serviceNames = {
        'carpet-cleaning': 'Carpet Cleaning',
        'office-cleaning': 'Office Cleaning',
        'general-cleaning': 'General Cleaning',
        'post-construction': 'Post-Construction',
        'disinfection': 'Disinfection',
        'upholstery-rug': 'Upholstery & Rug'
    };

    // Service image mapping (you can replace these URLs with your actual images)
    const serviceImages = {
        'carpet-cleaning': 'https://placehold.co/600x400/1A8A5A/FFFFFF?text=Carpet+Cleaning',
        'office-cleaning': 'https://placehold.co/600x400/1A8A5A/FFFFFF?text=Office+Cleaning',
        'general-cleaning': 'https://placehold.co/600x400/1A8A5A/FFFFFF?text=General+Cleaning',
        'post-construction': 'https://placehold.co/600x400/1A8A5A/FFFFFF?text=Post+Construction',
        'disinfection': 'https://placehold.co/600x400/1A8A5A/FFFFFF?text=Disinfection',
        'upholstery-rug': 'https://placehold.co/600x400/1A8A5A/FFFFFF?text=Upholstery+%26+Rug'
    };

    // Service descriptions
    const serviceDescriptions = {
        'carpet-cleaning': 'Professional steam extraction, stain removal, and deodorizing. We use eco-friendly products to revive your carpets and extend their lifespan.',
        'office-cleaning': 'Comprehensive office sanitization including desk cleaning, floor care, restroom hygiene, and common area refresh. Keep your workspace productive and healthy.',
        'general-cleaning': 'Complete home maintenance including dusting, mopping, bathroom deep cleaning, and surface sanitization. Perfect for regular upkeep.',
        'post-construction': 'Heavy-duty cleaning after construction or renovation. We handle dust removal, debris cleanup, and final polishing to make your space move-in ready.',
        'disinfection': 'Hospital-grade sanitization using approved disinfectants. Ideal for clinics, schools, offices, and high-traffic areas requiring maximum hygiene.',
        'upholstery-rug': 'Gentle yet effective cleaning for sofas, chairs, rugs, and carpets. Pet odor treatment and allergy-friendly solutions available.'
    };

    document.querySelectorAll('.service-item').forEach(item => {
        item.addEventListener('click', function() {
            const serviceKey = this.dataset.service;
            currentService = serviceKey;
            modalTitle.textContent = serviceNames[serviceKey] || 'Service';
            modalTag.textContent = serviceNames[serviceKey] + ' - ' + (serviceDescriptions[serviceKey] || 'Premium cleaning service');
            
            // Display image
            const imgSrc = serviceImages[serviceKey] || '';
            modalImageDisplay.innerHTML = `
                <img src="${imgSrc}" alt="${serviceNames[serviceKey]}" style="width:100%; max-height:400px; object-fit:cover; display:block;">
                <div style="padding: 16px 20px; background: #f8fafc; border-top: 1px solid #e2e8f0;">
                    <p style="color: #475569; font-size: 0.95rem; line-height: 1.6;">${serviceDescriptions[serviceKey] || 'Premium cleaning service tailored to your needs.'}</p>
                </div>
            `;
            
            modal.classList.add('active');
            document.body.style.overflow = 'hidden';
        });
    });

    function closeModal() {
        modal.classList.remove('active');
        document.body.style.overflow = 'auto';
    }

    modalClose.addEventListener('click', closeModal);
    modal.addEventListener('click', function(e) {
        if (e.target === this) closeModal();
    });
    document.addEventListener('keydown', function(e) {
        if (e.key === 'Escape') closeModal();
    });

    // ===== "OTHER" SERVICE DROPDOWN =====
    const serviceSelect = document.getElementById('serviceSelect');
    const otherInput = document.getElementById('otherServiceInput');

    serviceSelect.addEventListener('change', function() {
        if (this.value === 'other') {
            otherInput.classList.add('active');
        } else {
            otherInput.classList.remove('active');
        }
    });

    // ===== FORM SUBMIT =====
    document.getElementById('appointmentForm').addEventListener('submit', function(e) {
        e.preventDefault();
        alert('✅ Thank you! A Careful Click representative will contact you soon.');
        this.reset();
        otherInput.classList.remove('active');
    });

    // ===== SMOOTH SCROLL =====
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            const targetId = this.getAttribute('href');
            if (targetId && targetId !== '#') {
                const target = document.querySelector(targetId);
                if (target) {
                    e.preventDefault();
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            }
        });
    });
</script>

</body>
</html>
