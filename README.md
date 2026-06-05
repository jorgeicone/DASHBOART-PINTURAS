<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora Automática de Pintura Automotriz</title>
    <style>
        :root {
            --primary-color: #2e7d32;
            --primary-light: #e8f5e9;
            --dark-color: #212121;
            --light-bg: #f5f5f7;
            --card-bg: #ffffff;
            --border-color: #e0e0e0;
            --accent-color: #1565c0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--light-bg);
            color: var(--dark-color);
            line-height: 1.6;
            padding: 15px;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 25px;
            background: linear-gradient(135deg, #1b5e20, #2e7d32);
            color: white;
            padding: 25px 20px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        header h1 {
            font-size: 22px;
            margin-bottom: 8px;
            font-weight: 700;
        }

        header p {
            font-size: 14px;
            opacity: 0.9;
        }

        .grid-layout {
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
        }

        @media (min-width: 768px) {
            .grid-layout {
                grid-template-columns: 1fr 1fr;
            }
        }

        .card {
            background-color: var(--card-bg);
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            border: 1px solid var(--border-color);
        }

        .card-title {
            font-size: 17px;
            margin-bottom: 18px;
            color: #1b5e20;
            display: flex;
            align-items: center;
            gap: 8px;
            border-bottom: 2px solid var(--primary-light);
            padding-bottom: 8px;
            font-weight: 600;
        }

        .form-group {
            margin-bottom: 18px;
        }

        label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
            font-size: 13px;
            color: #424242;
        }

        select {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            background-color: #fafafa;
            font-size: 14px;
            color: var(--dark-color);
            outline: none;
            transition: all 0.3s;
            cursor: pointer;
        }

        select:focus {
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.15);
        }

        .segmented-control {
            display: flex;
            background-color: #eee;
            padding: 4px;
            border-radius: 8px;
        }

        .segmented-button {
            flex: 1;
            border: none;
            background: none;
            padding: 10px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            border-radius: 6px;
            transition: all 0.2s;
            color: #666;
        }

        .segmented-button.active {
            background-color: white;
            color: var(--primary-color);
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .upload-zone {
            border: 2px dashed #a5d6a7;
            padding: 15px;
            text-align: center;
            background-color: #e8f5e9;
            border-radius: 8px;
            cursor: pointer;
            margin-bottom: 15px;
            transition: background 0.3s;
            font-size: 14px;
            font-weight: 500;
            color: #2e7d32;
        }

        .upload-zone:hover {
            background-color: #c8e6c9;
        }

        #canvasContainer {
            width: 100%;
            max-height: 280px;
            overflow: auto;
            border-radius: 8px;
            margin-top: 10px;
            display: none;
            border: 1px solid var(--border-color);
            background: #eee;
            text-align: center;
        }

        canvas {
            cursor: crosshair;
            max-width: 100%;
            display: block;
            margin: 0 auto;
        }

        .color-preview-box {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-top: 15px;
            padding: 12px;
            border-radius: 8px;
            background-color: #fafafa;
            border: 1px solid var(--border-color);
        }

        .color-circle {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 2px solid white;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
            background-color: #2e7d32;
        }

        .color-info h4 {
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 2px;
        }
        .color-info p {
            font-size: 11px;
            color: #666;
        }

        .results-panel {
            background: linear-gradient(180deg, #ffffff, #fafafa);
        }

        .total-badge {
            text-align: center;
            background-color: var(--primary-light);
            color: var(--primary-color);
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            border: 1px solid rgba(46,125,50,0.2);
        }

        .total-badge span:first-child {
            font-size: 12px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .total-badge .amount {
            font-size: 28px;
            font-weight: 800;
            display: block;
            margin-top: 2px;
        }

        .component-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid var(--border-color);
        }

        .component-row:last-child {
            border-bottom: none;
        }

        .component-name {
            display: flex;
            flex-direction: column;
        }

        .component-title {
            font-weight: 600;
            font-size: 14px;
            color: #212121;
        }

        .component-desc {
            font-size: 11px;
            color: #757575;
            margin-top: 2px;
        }

        .component-value {
            font-size: 16px;
            font-weight: 700;
            color: #1b5e20;
            background: #e8f5e9;
            padding: 4px 10px;
            border-radius: 6px;
        }

        .info-tip {
            margin-top: 15px;
            background-color: #fffde7;
            border-left: 4px solid #fbc02d;
            padding: 10px 12px;
            border-radius: 0 8px 8px 0;
            font-size: 12px;
            color: #5d4037;
            line-height: 1.4;
        }

        .hidden-input {
            display: none;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>🎨 Mezclador Inteligente de Pintura</h1>
        <p>Calcula los mililitros exactos y extrae el color de tu foto automáticamente</p>
    </header>

    <div class="grid-layout">
        <!-- SECCIÓN 1: DATOS -->
        <div class="card">
            <div class="card-title">🚗 1. Configuración de la Pieza</div>
            
            <div class="form-group">
                <label>¿Qué vas a pintar?</label>
                <select id="vehiclePart" onchange="calculateMix()">
                    <option value="capo" selected>Capó / Cofre delantero (Mediano)</option>
                    <option value="puerta">Una Puerta lateral</option>
                    <option value="techo">Techo del auto</option>
                    <option value="maletero">Tapa del Maletero / Baúl</option>
                    <option value="parachoques">Un Parachoques / Defensa</option>
                    <option value="guardabarros">Un Guardabarros / Salpicadera</option>
                    <option value="auto_completo">Auto Entero (Pintura General)</option>
                    <option value="retoque">Retoque de Raspón o Detalle</option>
                </select>
            </div>

            <div class="form-group">
                <label>Número de Manos (Capas):</label>
                <div class="segmented-control">
                    <button class="segmented-button active" id="btnManos2" onclick="setManos(2)">2 Manos</button>
                    <button class="segmented-button" id="btnManos3" onclick="setManos(3)">3 Manos</button>
                </div>
            </div>

            <div class="form-group">
                <label>Fórmula de Mezcla (Pintura:Catalizador:Diluyente):</label>
                <select id="mixRatio" onchange="calculateMix()">
                    <option value="411" selected>4:1:1 (Poliuretano estándar)</option>
                    <option value="210">2:1 (Barniz o Altos Sólidos)</option>
                    <option value="110">1:1 (Base Bicapa)</option>
                    <option value="811">8:1:1 (Esmaltes específicos)</option>
                </select>
            </div>

            <div class="card-title" style="margin-top:25px;">📸 2. Lector de Color (Opcional)</div>
            
            <div class="upload-zone" onclick="document.getElementById('imageLoader').click()">
                <span>📁 Toca aquí para subir la foto de tu auto</span>
                <input type="file" id="imageLoader" class="hidden-input" accept="image/*">
            </div>

            <div id="canvasContainer">
                <div style="font-size:11px; padding:6px; color:#424242; background:#fff; border-bottom:1px solid #ddd;">👆 Toca cualquier parte de la imagen para copiar su color</div>
                <canvas id="imageCanvas"></canvas>
            </div>

            <div class="color-preview-box">
                <div class="color-circle" id="colorSample"></div>
                <div class="color-info">
                    <h4 id="colorHex">#2e7d32</h4>
                    <p id="colorRgb">RGB: 46, 125, 50</p>
                </div>
            </div>
        </div>

        <!-- SECCIÓN 2: RESULTADOS -->
        <div class="card results-panel">
            <div class="card-title">📊 3. Mezcla Exacta Requerida</div>
            
            <div class="total-badge">
                <span>Volumen Total a Preparar</span>
                <span class="amount" id="totalVolume">0 ml</span>
            </div>

            <div class="component-row">
                <div class="component-name">
                    <span class="component-title">🎨 Pintura Pura</span>
                    <span class="component-desc">Color base antes de catalizar</span>
                </div>
                <div class="component-value" id="paintVol">0 ml</div>
            </div>

            <div class="component-row">
                <div class="component-name">
                    <span class="component-title">🧪 Catalizador</span>
                    <span class="component-desc">Endurecedor químico</span>
                </div>
                <div class="component-value" id="catalystVol">0 ml</div>
            </div>

            <div class="component-row">
                <div class="component-name">
                    <span class="component-title">💧 Diluyente</span>
                    <span class="component-desc">Thinner para ajustar viscosidad</span>
                </div>
                <div class="component-value" id="thinnerVol">0 ml</div>
            </div>

            <div class="info-tip">
                💡 <b>Nota:</b> El cálculo incluye automáticamente un 10% adicional como margen de seguridad para compensar la pintura que queda en el vaso y en los conductos de la pistola.
            </div>
            
            <div style="margin-top: 15px; font-size:11px; color:#9e9e9e; text-align:center;" id="areaDetails">
                Área estimada: 0 m²
            </div>
        </div>
    </div>
</div>

<script>
    let numManos = 2;

    const areaPresets = {
        capo: 1.5,
        puerta: 1.0,
        techo: 2.0,
        maletero: 1.2,
        parachoques: 1.1,
        guardabarros: 0.8,
        auto_completo: 13.0,
        retoque: 0.15
    };

    function setManos(manos) {
        numManos = manos;
        document.getElementById('btnManos2').classList.toggle('active', manos === 2);
        document.getElementById('btnManos3').classList.toggle('active', manos === 3);
        calculateMix();
    }

    function calculateMix() {
        const part = document.getElementById('vehiclePart').value;
        const ratio = document.getElementById('mixRatio').value;
        
        const baseArea = areaPresets[part];
        const totalAreaCoats = baseArea * numManos;
        
        let totalMlNeeded = (totalAreaCoats / 9) * 1000;
        totalMlNeeded = totalMlNeeded * 1.10; // +10% margen
        
        if (totalMlNeeded < 30 && part === 'retoque') {
            totalMlNeeded = 30; // Mínimo para que la pistola succione
        }

        let paint = 0, catalyst = 0, thinner = 0;

        if (ratio === "411") {
            paint = (totalMlNeeded / 6) * 4;
            catalyst = (totalMlNeeded / 6) * 1;
            thinner = (totalMlNeeded / 6) * 1;
        } else if (ratio === "210") {
            paint = (totalMlNeeded / 3) * 2;
            catalyst = (totalMlNeeded / 3) * 1;
            thinner = 0;
        } else if (ratio === "110") {
            paint = (totalMlNeeded / 2) * 1;
            catalyst = 0;
            thinner = (totalMlNeeded / 2) * 1;
        } else if (ratio === "811") {
            paint = (totalMlNeeded / 10) * 8;
            catalyst = (totalMlNeeded / 10) * 1;
            thinner = (totalMlNeeded / 10) * 1;
        }

        document.getElementById('totalVolume').innerText = Math.round(totalMlNeeded) + " ml";
        document.getElementById('paintVol').innerText = Math.round(paint) + " ml";
        document.getElementById('catalystVol').innerText = Math.round(catalyst) + " ml";
        document.getElementById('thinnerVol').innerText = Math.round(thinner) + " ml";
        document.getElementById('areaDetails').innerText = `Área estimada de la pieza: ${baseArea} m² (Total a pintar con ${numManos} manos: ${totalAreaCoats.toFixed(1)} m²)`;
    }

    const imageLoader = document.getElementById('imageLoader');
    const canvas = document.getElementById('imageCanvas');
    const ctx = canvas.getContext('2d');
    const canvasContainer = document.getElementById('canvasContainer');

    imageLoader.addEventListener('change', handleImage, false);

    function handleImage(e) {
        if(!e.target.files || e.target.files.length === 0) return;
        const reader = new FileReader();
        reader.onload = function(event){
            const img = new Image();
            img.onload = function(){
                const maxWidth = window.innerWidth > 600 ? 500 : window.innerWidth - 80;
                let width = img.width;
                let height = img.height;
                
                if (width > maxWidth) {
                    height = (maxWidth / width) * height;
                    width = maxWidth;
                }
                
                canvas.width = width;
                canvas.height = height;
                ctx.drawImage(img, 0, 0, width, height);
                canvasContainer.style.display = 'block';
            }
            img.src = event.target.result;
        }
        reader.readAsDataURL(e.target.files[0]);
    }

    canvas.addEventListener('click', function(e) {
        const rect = canvas.getBoundingClientRect();
        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;
        
        const scaleX = canvas.width / rect.width;
        const scaleY = canvas.height / rect.height;
        
        const pixel = ctx.getImageData(x * scaleX, y * scaleY, 1, 1).data;
        const r = pixel[0], g = pixel[1], b = pixel[2];
        
        const hex = "#" + ((1 << 24) + (r << 16) + (g << 8) + b).toString(16).slice(1);
        
        document.getElementById('colorSample').style.backgroundColor = hex;
        document.getElementById('colorHex').innerText = hex.toUpperCase();
        document.getElementById('colorRgb').innerText = `RGB: ${r}, ${g}, ${b}`;
    });

    window.onload = function() {
        calculateMix();
    };
</script>
</body>
</html>
