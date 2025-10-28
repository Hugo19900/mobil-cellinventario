<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>KYTE Inventory Mejorado</title>
    <style>
        /* --- ESTILOS GENERALES --- */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: 'Segoe UI', Tahoma, sans-serif; 
            /* FONDO DEGRADADO COMPLETO: */
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #fff; 
            -webkit-font-smoothing:antialiased; 
            -moz-osx-font-smoothing:grayscale;
            /* CUBRE TODA LA ALTURA DEL VIEWPORT */
            min-height: 100vh;
        }
        .hide { display: none !important; }

        /* --- PANTALLAS DE AUTENTICACIÓN --- */
        .login-screen { 
            display: flex; 
            justify-content: center; 
            align-items: center; 
            /* ASEGURA QUE EL CONTENEDOR CUBRA TODA LA ALTURA PARA CENTRAR EL FORMULARIO */
            min-height: 100vh; 
            padding: 20px; 
        }
        .login-box { 
            /* ESTE ES EL FONDO DE LA CAJA DE LOGIN, NO EL FONDO DE PANTALLA COMPLETA */
            background: rgba(45, 49, 66, 0.95); 
            padding: 40px; 
            border-radius: 20px; 
            box-shadow: 0 20px 60px rgba(0,0,0,0.5); 
            width: 100%; 
            max-width: 400px;
            backdrop-filter: blur(10px);
        }
        .login-box h2 { 
            color: #00d9ff; 
            margin-bottom: 30px; 
            text-align: center; 
            font-size: 28px; 
        }
        .form-group { margin-bottom: 20px; position: relative; }
        .form-group label { 
            display: block; 
            margin-bottom: 8px; 
            color: #a0a4b8; 
            font-weight: 500; 
        }
        .form-group input, .form-group select { 
            width: 100%; 
            padding: 14px; 
            background: rgba(26, 29, 41, 0.8); 
            border: 2px solid #3d4152; 
            border-radius: 12px; 
            font-size: 16px; 
            color: #fff; 
        }
        .form-group input:focus, .form-group select:focus { 
            outline: none; 
            border-color: #00d9ff; 
        }
        .btn { 
            width: 100%; 
            padding: 16px; 
            background: linear-gradient(135deg, #00d9ff 0%, #0099ff 100%); 
            color: white; 
            border: none; 
            border-radius: 12px; 
            font-size: 16px; 
            font-weight: 700; 
            cursor: pointer; 
            transition: transform 0.2s, box-shadow 0.2s; 
        }
        .btn:hover { 
            transform: translateY(-2px); 
            box-shadow: 0 10px 20px rgba(0, 217, 255, 0.3); 
        }
        .link-box { 
            text-align: center; 
            margin-top: 20px; 
            color: #a0a4b8; 
        }
        .link-box a { 
            color: #00d9ff; 
            cursor: pointer; 
            margin: 0 5px; 
            text-decoration: none;
        }
        .link-box a:hover {
            text-decoration: underline;
        }
        .error-message { 
            color: #ff4444; 
            font-size: 12px; 
            margin-top: 5px; 
            display: none; 
        }
        .form-group input.error { border-color: #ff4444; }

        /* --- APP CONTAINER --- */
        .app { 
            min-height: 100vh; 
            padding-bottom: 80px;
            background: #1a1d29;
        }
        .header { 
            background: #2d3142; 
            padding: 20px; 
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            border-bottom: 2px solid #3d4152;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }
        .header-title { 
            font-size: 24px; 
            font-weight: 700; 
            color: #00d9ff; 
        }
        .header-right { 
            display: flex; 
            gap: 15px; 
            align-items: center; 
        }
        .logout { 
            background: transparent; 
            border: none; 
            color: #a0a4b8; 
            font-size: 24px; 
            cursor: pointer;
            transition: color 0.2s;
        }
        .logout:hover {
            color: #ff4444;
        }
        .alert { 
            background: linear-gradient(135deg, #ff6b6b 0%, #ff4444 100%); 
            padding: 15px 20px; 
            margin: 20px; 
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(255, 68, 68, 0.3);
        }

        /* --- DASHBOARD --- */
        .stats { 
            display: grid; 
            grid-template-columns: repeat(2, 1fr); 
            gap: 15px; 
            padding: 20px; 
        }
        .stat-card { 
            background: #2d3142; 
            border-radius: 16px; 
            padding: 20px; 
            border: 2px solid #3d4152;
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .stat-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 217, 255, 0.2);
        }
        #lowStockCard { cursor: pointer; }
        .stat-card h4 { 
            color: #7c819c; 
            font-size: 14px; 
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .stat-value { 
            font-size: 32px; 
            font-weight: 700; 
            color: #00d9ff; 
        }
        .badge { 
            padding: 6px 12px; 
            border-radius: 20px; 
            font-size: 12px; 
            font-weight: 600; 
        }
        .badge-active { background: #00ff88; color: #000; }
        .badge-inactive { background: #ff4444; color: #fff; }
        
        .btn-clear-user { 
            background: linear-gradient(135deg, #cc0000 0%, #a00000 100%); 
            color: white; 
            margin: 20px;
            padding: 12px;
            font-size: 14px;
            width: calc(100% - 40px);
            display: block;
            border: none;
            border-radius: 12px;
            font-weight: 700;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .btn-clear-user:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(204, 0, 0, 0.3);
        }

        /* --- PRODUCTS --- */
        .search-area { 
            padding: 20px; 
            display: flex; 
            gap: 15px; 
            flex-wrap: wrap;
            background: #2d3142;
            border-bottom: 2px solid #3d4152;
        }
        .search-area input,
        .search-area select {
            flex: 1;
            min-width: 200px;
            padding: 12px;
            background: #1a1d29;
            border: 2px solid #3d4152;
            border-radius: 10px;
            color: #fff;
            font-size: 14px;
        }
        .search-area input:focus,
        .search-area select:focus {
            outline: none;
            border-color: #00d9ff;
        }
        .products { padding: 20px; }
        .product { 
            background: #2d3142; 
            border-radius: 16px; 
            padding: 20px; 
            margin-bottom: 16px; 
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            border: 2px solid #3d4152; 
            transition: border-color 0.2s, transform 0.2s;
        }
        .product:hover {
            border-color: #00d9ff;
            transform: translateX(5px);
        }
        .product h3 {
            color: #00d9ff;
            margin-bottom: 8px;
        }
        .product-info {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            color: #a0a4b8;
            font-size: 14px;
        }
        .product-info .price {
            color: #ffd700;
            font-weight: 700;
        }
        .low { color: #ff4444; font-weight: 600; } 
        .low-stock-filter-tag { 
            background: #ff4444; 
            color: white; 
            padding: 8px 15px; 
            border-radius: 20px; 
            font-size: 14px;
            cursor: pointer;
            transition: transform 0.2s;
        }
        .low-stock-filter-tag:hover {
            transform: scale(1.05);
        }
        .product-actions { 
            display: flex; 
            gap: 10px;
            flex-wrap: wrap;
        }
        .add-btn, .edit-btn, .delete-btn { 
            border: none; 
            border-radius: 10px; 
            padding: 10px 15px; 
            font-weight: 700; 
            cursor: pointer; 
            transition: transform 0.2s, box-shadow 0.2s;
            font-size: 14px;
        }
        .add-btn { 
            background: linear-gradient(135deg, #00d9ff 0%, #0099ff 100%); 
            color: white; 
        }
        .edit-btn { 
            background: #ffd700; 
            color: #1a1d29; 
        }
        .delete-btn { 
            background: #ff4444; 
            color: white; 
        }
        .add-btn:hover,
        .edit-btn:hover,
        .delete-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0,0,0,0.3);
        }

        /* --- NAVIGATION --- */
        .nav { 
            position: fixed; 
            bottom: 0; 
            left: 0; 
            right: 0; 
            background: #2d3142; 
            border-top: 2px solid #3d4152; 
            display: flex; 
            justify-content: space-around; 
            padding: 12px 0; 
            z-index: 1000;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.2);
        }
        .nav-item { 
            display: flex; 
            flex-direction: column; 
            align-items: center; 
            gap: 5px; 
            color: #7c819c; 
            font-size: 12px; 
            padding: 8px 16px; 
            cursor: pointer; 
            background: transparent; 
            border: none;
            transition: color 0.2s, background 0.2s;
            border-radius: 8px;
        }
        .nav-item.active { 
            color: #00d9ff; 
            background: rgba(0, 217, 255, 0.1); 
        }
        .nav-item:hover {
            background: rgba(0, 217, 255, 0.05);
        }
        .nav-item span { font-size: 24px; }

        /* --- MODALS --- */
        .modal { 
            display: none; 
            position: fixed; 
            top: 0; 
            left: 0; 
            right: 0; 
            bottom: 0; 
            background: rgba(0, 0, 0, 0.85); 
            z-index: 2000; 
            padding: 20px; 
            overflow-y: auto;
        }
        .modal-content { 
            background: #2d3142; 
            border-radius: 20px; 
            padding: 30px; 
            max-width: 500px; 
            margin: 50px auto;
            box-shadow: 0 20px 60px rgba(0,0,0,0.5);
        }
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            border-bottom: 2px solid #3d4152;
            padding-bottom: 15px;
        }
        .modal-header h2 {
            color: #00d9ff;
            font-size: 24px;
        }
        .close {
            background: transparent;
            border: none;
            color: #a0a4b8;
            font-size: 32px;
            cursor: pointer;
            transition: color 0.2s;
            line-height: 1;
        }
        .close:hover {
            color: #ff4444;
        }

        /* --- CART --- */
        #cartList { 
            margin-top: 20px; 
            padding: 15px; 
            border-radius: 10px; 
            background: #1a1d29; 
            max-height: 300px; 
            overflow-y: auto;
            border: 2px solid #3d4152;
        }
        .cart-item { 
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            padding: 12px; 
            border-bottom: 1px solid #3d4152;
            background: #2d3142;
            margin-bottom: 10px;
            border-radius: 8px;
        }
        .cart-item:last-child {
            margin-bottom: 0;
        }
        .cart-item-name {
            color: #00d9ff;
            font-weight: 600;
        }
        .cart-item-qty {
            color: #a0a4b8;
        }
        .cart-item-remove {
            background: #ff4444;
            color: white;
            border: none;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            cursor: pointer;
            font-size: 16px;
            line-height: 1;
            transition: transform 0.2s;
        }
        .cart-item-remove:hover {
            transform: scale(1.1);
        }
        #cartTotalDisplay { 
            text-align: right; 
            font-size: 24px; 
            font-weight: 700; 
            color: #00ff88; 
            margin-top: 15px; 
            padding-top: 15px; 
            border-top: 2px solid #3d4152; 
        }
        .add-to-cart-btn { 
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%) !important;
        }

        /* --- TOAST --- */
        #toastContainer { 
            position: fixed; 
            top: 20px; 
            right: 20px; 
            z-index: 3000; 
        }
        .toast { 
            background: #2d3142; 
            color: #fff; 
            padding: 15px 20px; 
            border-radius: 10px; 
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5); 
            margin-bottom: 10px; 
            transition: opacity 0.3s, transform 0.3s; 
            opacity: 0; 
            transform: translateX(100%); 
            border-left: 5px solid #00d9ff; 
            min-width: 250px; 
        }
        .toast.show { 
            opacity: 1; 
            transform: translateX(0); 
        }
        .toast.error { border-left-color: #ff4444; }
        .toast-title {
            font-weight: 700;
            margin-bottom: 5px;
            color: #00d9ff;
        }
        .toast-message {
            color: #a0a4b8;
            font-size: 14px;
        }

        /* --- ADMIN DASHBOARD --- */
        .user-card { 
            background: #2d3142; 
            border-radius: 12px; 
            padding: 20px; 
            margin-bottom: 15px; 
            border: 2px solid #3d4152;
            transition: transform 0.2s;
        }
        .user-card:hover {
            transform: translateY(-2px);
        }
        .user-card-header { 
            display: flex; 
            justify-content: space-between; 
            align-items: center; 
            gap: 15px;
        }
        .user-info-card h4 { 
            color: #00d9ff; 
            margin-bottom: 5px;
            font-size: 18px;
        }
        .user-info-card p { 
            color: #a0a4b8; 
            font-size: 14px; 
        }
        .user-actions {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        .btn-activate { 
            background: #00ff88; 
            color: #1a1d29; 
            border: none; 
            padding: 10px 15px; 
            border-radius: 8px; 
            cursor: pointer;
            font-weight: 700;
            transition: transform 0.2s;
        }
        .btn-activate:hover {
            transform: translateY(-2px);
        }
        .btn-deactivate { 
            background: #ff4444; 
            color: white; 
            border: none; 
            padding: 10px 15px; 
            border-radius: 8px; 
            cursor: pointer;
            font-weight: 700;
            transition: transform 0.2s;
        }
        .btn-deactivate:hover {
            transform: translateY(-2px);
        }
        .btn-delete-user { 
            background: #cc0000; 
            color: white; 
            border: none; 
            padding: 10px 15px; 
            border-radius: 8px; 
            cursor: pointer;
            font-weight: 700;
            transition: transform 0.2s;
        }
        .btn-delete-user:hover {
            transform: translateY(-2px);
        }
        .lic-timer { 
            font-size: 12px; 
            color: #00ff88; 
            font-weight: 600; 
            margin-top: 5px; 
        }
        .lic-inactive { color: #ff4444 !important; }
        
        .btn-danger { 
            background: linear-gradient(135deg, #ff4444 0%, #cc0000 100%); 
            color: white; 
            margin-top: 20px;
            width: 100%;
            padding: 12px;
            font-size: 14px;
            border: none;
            border-radius: 12px;
            font-weight: 700;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .btn-danger:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(255, 68, 68, 0.3);
        }

        /* --- SALES HISTORY --- */
        .day-card { 
            background: #2d3142; 
            border: 2px solid #3d4152; 
            border-radius: 14px; 
            margin-bottom: 14px; 
            overflow: hidden; 
            box-shadow: 0 4px 10px rgba(0,0,0,0.2); 
            transition: transform 0.2s; 
        }
        .day-card:hover { transform: translateY(-2px); }
        .day-header { 
            display:flex; 
            align-items:center; 
            justify-content:space-between; 
            padding: 16px 20px; 
            cursor: pointer; 
            gap: 12px;
            background: rgba(0, 217, 255, 0.05);
        }
        .day-left { display:flex; flex-direction:column; gap:6px; }
        .day-date { 
            color:#00d9ff; 
            font-weight:700; 
            font-size:16px; 
        }
        .day-meta { 
            color:#7c819c; 
            font-size:12px; 
        }
        .day-right { 
            display:flex; 
            align-items:center; 
            gap:12px; 
        }
        .day-total { 
            background: linear-gradient(135deg, #00ff88 0%, #00b981 100%); 
            padding:8px 16px; 
            border-radius:12px; 
            color:#000; 
            font-weight:800;
            font-size: 16px;
        }
        .day-salecount { 
            color:#a0a4b8; 
            font-weight:700; 
            font-size:14px; 
        }
        .chev { 
            font-size:20px; 
            color:#a0a4b8; 
            transform:rotate(0deg); 
            transition: transform 0.25s ease; 
        }
        .chev.open { 
            transform:rotate(180deg); 
            color:#00d9ff; 
        }

        .day-content { 
            max-height: 0; 
            overflow: hidden; 
            transition: max-height 0.35s ease, padding 0.25s ease; 
            padding: 0 20px; 
        }
        .day-content.open { 
            padding: 15px 20px 20px 20px; 
        }
        .day-sales-list { 
            display:flex; 
            flex-direction:column; 
            gap:10px; 
            margin-top:6px; 
        }
        .sale-compact { 
            background:#1a1d29; 
            border-radius:10px; 
            padding:15px; 
            border:2px solid #3d4152; 
            display:flex; 
            justify-content:space-between; 
            align-items:center; 
            transition: border-color 0.2s, transform 0.2s; 
        }
        .sale-compact:hover { 
            border-color: #00d9ff;
            transform: translateX(5px);
        }
        .sale-compact .left { 
            display:flex; 
            flex-direction:column; 
            gap:6px;
            cursor: pointer;
            flex: 1;
        }
        .sale-compact .right { 
            display:flex; 
            align-items:center; 
            gap:12px; 
        }
        .sale-compact .small { 
            color:#a0a4b8; 
            font-size:13px; 
        }
        .sale-compact .strong { 
            color:#00ff88; 
            font-weight:700;
            font-size: 15px;
        }
        .btn-delete-sale { 
            background: #ff4444; 
            color: white; 
            border: none; 
            border-radius: 8px; 
            padding: 8px 12px; 
            font-weight: 700; 
            cursor: pointer; 
            font-size: 14px;
            transition: transform 0.2s;
        }
        .btn-delete-sale:hover {
            transform: scale(1.1);
        }
        .empty-sales { 
            text-align:center; 
            color:#7c819c; 
            padding:40px 20px;
            font-size: 16px;
        }

        /* --- SALE DETAIL MODAL --- */
        .sale-detail-item { 
            display: flex; 
            justify-content: space-between; 
            padding: 12px; 
            border-bottom: 1px solid #3d4152;
            background: #1a1d29;
            margin-bottom: 8px;
            border-radius: 8px;
        }
        .sale-detail-item:last-child {
            margin-bottom: 0;
        }
        .detail-total { 
            font-size: 24px; 
            font-weight: 700; 
            color: #00ff88; 
            margin-top: 20px; 
            text-align: right;
            padding-top: 15px;
            border-top: 2px solid #3d4152;
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 600px) {
            .stats { grid-template-columns: 1fr; }
            .day-header { padding: 14px 16px; }
            .day-content { padding: 12px 16px; }
            .user-actions { 
                flex-direction: column; 
                width: 100%;
            }
            .user-actions button {
                width: 100%;
            }
            .product {
                flex-direction: column;
                align-items: flex-start;
                gap: 15px;
            }
            .product-actions {
                width: 100%;
            }
            .product-actions button {
                flex: 1;
            }
            .search-area {
                flex-direction: column;
            }
            .search-area input,
            .search-area select {
                width: 100%;
            }
        }

        /* --- SCROLLBAR STYLING --- */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #1a1d29;
        }
        ::-webkit-scrollbar-thumb {
            background: #3d4152;
            border-radius: 5px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #00d9ff;
        }
    </style>
</head>
<body>
    <div id="toastContainer"></div>

    <div id="login" class="login-screen">
        <div class="login-box">
            <h2><span id="loginTitle">🔐 Iniciar Sesión</span></h2>
            <div class="form-group"><label>Usuario</label><input type="text" id="username"></div>
            <div class="form-group"><label>Contraseña</label><input type="password" id="password"></div>
            <button class="btn" onclick="login()">Entrar</button>
            <div class="link-box">
                <a onclick="toggleMode()"><span id="modeText">Cambiar a Admin</span></a> | 
                <a onclick="showRegister()" id="regLink">Registrarse</a>
            </div>
        </div>
    </div>

    <div id="register" class="login-screen hide">
        <div class="login-box">
            <h2>📝 Registro</h2>
            <div class="form-group">
                <label>Usuario</label><input type="text" id="regUsername"><div id="regUsernameError" class="error-message"></div>
            </div>
            <div class="form-group">
                <label>Contraseña</label><input type="password" id="regPassword"><div id="regPasswordError" class="error-message"></div>
            </div>
            <div class="form-group">
                <label>Confirmar</label><input type="password" id="regPassword2">
            </div>
            <div class="form-group">
                <label>Email</label><input type="email" id="regEmail"><div id="regEmailError" class="error-message"></div>
            </div>
            <button class="btn" onclick="register()">Registrarse</button>
            <div class="link-box"><a onclick="showLogin()">Volver</a></div>
        </div>
    </div>

    <div id="app" class="app hide">
        <div class="header">
            <div class="header-title">📦 KYTE Inventory</div>
            <div class="header-right">
                <span id="statusBadge" class="badge"></span>
                <button class="logout" onclick="logout()">🚪</button>
            </div>
        </div>

        <div id="warningAlert" class="alert hide">
            <strong>⚠️ Sistema Inactivo</strong><br>Contacte al administrador
        </div>

        <div id="dashView">
            <div id="userDash" class="hide">
                <div class="stats">
                    <div class="stat-card"><h4>Productos</h4><div class="stat-value" id="totalProd">0</div></div>
                    <div class="stat-card" id="lowStockCard" onclick="showLowStockProducts()">
                        <h4>Bajo Stock</h4>
                        <div class="stat-value low" id="lowStock">0</div>
                    </div>
                    <div class="stat-card"><h4>Ventas Hoy</h4><div class="stat-value" style="color: #00ff88;" id="todaySales">0</div></div>
                    <div class="stat-card"><h4>Ingresos</h>
            </div>
        </div>
    </div>

    </body>
</html>
