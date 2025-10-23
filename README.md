<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Generador de Ticket de Venta</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Configuración de la fuente Inter para un aspecto moderno */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }

        /* Estilos específicos para la impresión del ticket */
        @media print {
            body * {
                visibility: hidden;
            }
            .printable-area, .printable-area * {
                visibility: visible;
            }
            .printable-area {
                /* Aumentamos el ancho de 300px a 350px para dar más espacio entre columnas */
                width: 350px; 
                position: absolute;
                left: 0;
                top: 0;
                margin: 0;
                padding: 10px;
                background-color: white;
                box-shadow: none;
                border: none;
            }
            /* Ocultar botón de imprimir en el ticket impreso */
            .printable-area #print-button {
                display: none;
            }
        }
    </style>
</head>
<body class="p-4 md:p-8">

    <div class="max-w-6xl mx-auto bg-white shadow-xl rounded-xl p-6 md:p-8">
        <h1 class="text-3xl font-extrabold text-gray-900 mb-6 border-b pb-2">Sistema de Venta Rápida</h1>

        <!-- Contenedor Principal: Formulario y Ticket -->
        <div class="flex flex-col lg:flex-row gap-8">
            
            <!-- 1. Sección de Ingreso de Items (Formulario) -->
            <div class="lg:w-1/2 p-4 bg-gray-50 rounded-lg shadow-inner">
                <h2 class="text-2xl font-semibold text-indigo-700 mb-4">Añadir Producto</h2>
                <form id="item-form" class="space-y-4">
                    <div>
                        <label for="name" class="block text-sm font-medium text-gray-700">Nombre del Producto</label>
                        <input type="text" id="name" required class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2.5 border">
                    </div>
                    <div class="flex space-x-4">
                        <div class="w-1/2">
                            <label for="quantity" class="block text-sm font-medium text-gray-700">Cantidad</label>
                            <input type="number" id="quantity" value="1" min="1" required class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2.5 border">
                        </div>
                        <div class="w-1/2">
                            <label for="price" class="block text-sm font-medium text-gray-700">Precio Unitario ($)</label>
                            <input type="number" id="price" min="0.01" step="0.01" required class="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2.5 border">
                        </div>
                    </div>
                    <button type="submit" class="w-full py-3 px-4 border border-transparent rounded-lg shadow-md text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 transition duration-150">
                        Añadir al Ticket
                    </button>
                </form>
            </div>

            <!-- 2. Sección del Ticket (Previsualización Imprimible) -->
            <div class="lg:w-1/2 p-4 bg-white rounded-lg shadow-2xl printable-area border border-gray-300">
                <div id="receipt-container" class="w-full mx-auto p-4 text-xs bg-white text-gray-900 leading-normal">
                    
                    <!-- Encabezado Fijo del Ticket -->
                    <div class="text-center mb-4 border-b border-dashed border-gray-400 pb-2">
                        <p class="text-lg font-bold">SOLUCIONES PARA TU PUNTO DE VENTA</p>
                        <p>Amapolas 1004, Col. Reforma</p>
                        <p>Tel/WhatsApp: 9512310332</p>
                        <p>Correo: rundl32x@gmail.com</p>
                        <p class="mt-1 font-semibold">TICKET DE VENTA</p>
                        <p id="receipt-date"></p>
                    </div>

                    <!-- Títulos de Columnas - Ajuste de ancho (w-1/6 a w-1/5) -->
                    <div class="flex font-semibold border-b border-gray-700 py-1">
                        <span class="w-2/5">Producto</span> <!-- 40% del ancho -->
                        <span class="w-1/5 text-right">Cant</span> <!-- 20% del ancho -->
                        <span class="w-1/5 text-right">Precio</span> <!-- 20% del ancho (Más espacio) -->
                        <span class="w-1/5 text-right">Total</span> <!-- 20% del ancho (Más espacio) -->
                    </div>

                    <!-- Lista de Items (se rellena con JS) -->
                    <div id="item-list" class="min-h-[50px]">
                        <p class="text-center text-gray-500 py-4">Añade productos para generar el ticket.</p>
                    </div>

                    <!-- Secciones de Totales (se rellena con JS) -->
                    <div class="mt-4 pt-2 border-t border-dashed border-gray-400">
                        <div class="flex justify-between">
                            <span>Subtotal:</span>
                            <span id="subtotal" class="font-medium"> $0.00</span>
                        </div>
                        <!-- Se eliminó la línea de IVA -->
                        <div class="flex justify-between mt-2 border-t border-gray-700 pt-2">
                            <span class="text-lg font-bold">TOTAL A PAGAR:</span>
                            <span id="grand-total" class="text-lg font-bold text-green-700"> $0.00</span>
                        </div>
                    </div>

                    <!-- Pie de Página Fijo del Ticket -->
                    <div class="text-center mt-6 pt-4 border-t border-dashed border-gray-400">
                        <p class="font-semibold text-sm">¡Gracias por su compra!</p>
                        <p class="text-xs text-red-600 font-semibold">Si requiere factura es +IVA</p>
                    </div>

                </div>

                <!-- Botón de Imprimir -->
                <button id="print-button" onclick="window.print()" class="mt-4 w-full py-2 px-4 border border-transparent rounded-lg shadow-sm text-sm font-medium text-white bg-green-600 hover:bg-green-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500 transition duration-150">
                    Imprimir Ticket
                </button>
            </div>
            
        </div>
    </div>

    <script>
        // Array para almacenar los productos del ticket
        let salesItems = [];
        // Se ha quitado la constante IVA_RATE
        
        // Elementos del DOM
        const itemListDiv = document.getElementById('item-list');
        const subtotalSpan = document.getElementById('subtotal');
        // Se ha quitado la referencia a taxSpan
        const grandTotalSpan = document.getElementById('grand-total');
        const receiptDate = document.getElementById('receipt-date');
        const form = document.getElementById('item-form');
        const nameInput = document.getElementById('name');
        const quantityInput = document.getElementById('quantity');
        const priceInput = document.getElementById('price');
        
        // Función para dar formato de moneda
        const formatCurrency = (amount) => {
            // Se utiliza 'MXN' para simular la moneda mexicana
            return new Intl.NumberFormat('es-MX', {
                style: 'currency',
                currency: 'MXN'
            }).format(amount);
        };

        // Función para actualizar la fecha del ticket
        const updateDate = () => {
            const now = new Date();
            const dateStr = now.toLocaleDateString('es-MX');
            const timeStr = now.toLocaleTimeString('es-MX');
            receiptDate.textContent = `Fecha: ${dateStr} - Hora: ${timeStr}`;
        };
        
        // Función para calcular y renderizar el ticket
        const renderReceipt = () => {
            // 1. Calcular Totales
            const subtotalAmount = salesItems.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            
            // El total a pagar es igual al subtotal (sin IVA)
            const grandTotalAmount = subtotalAmount;

            // 2. Renderizar la lista de items
            itemListDiv.innerHTML = ''; // Limpia la lista anterior
            if (salesItems.length === 0) {
                itemListDiv.innerHTML = '<p class="text-center text-gray-500 py-4">Añade productos para generar el ticket.</p>';
            } else {
                salesItems.forEach((item, index) => {
                    const totalItem = item.price * item.quantity;
                    const itemElement = document.createElement('div');
                    // Actualización de clases para reflejar el nuevo ancho de columna
                    itemElement.className = 'flex border-b border-dashed border-gray-200 py-1 items-center';
                    
                    // Nota: Se elimina el prefijo 'MX$' del formato para una apariencia de ticket más limpia
                    const priceFormatted = formatCurrency(item.price).replace('MX$', '').trim();
                    const totalFormatted = formatCurrency(totalItem).replace('MX$', '').trim();

                    // Ajuste de anchos de columna en el item
                    itemElement.innerHTML = `
                        <span class="w-2/5">${item.name}</span>
                        <span class="w-1/5 text-right">${item.quantity}</span>
                        <span class="w-1/5 text-right">${priceFormatted}</span>
                        <span class="w-1/5 text-right font-medium">${totalFormatted}</span>
                    `;
                    itemListDiv.appendChild(itemElement);
                });
            }

            // 3. Renderizar Totales
            subtotalSpan.textContent = formatCurrency(subtotalAmount);
            // Se ha quitado la línea para renderizar el impuesto
            grandTotalSpan.textContent = formatCurrency(grandTotalAmount);
        };

        // Manejador del Formulario
        form.addEventListener('submit', (e) => {
            e.preventDefault();

            // Validación de los inputs
            const name = nameInput.value.trim();
            const quantity = parseFloat(quantityInput.value);
            const price = parseFloat(priceInput.value);

            if (name === "" || isNaN(quantity) || quantity <= 0 || isNaN(price) || price <= 0) {
                console.error("Por favor, ingresa datos válidos.");
                return;
            }

            // Crear el nuevo item
            const newItem = {
                name: name,
                quantity: quantity,
                price: price
            };

            // Añadir al array y actualizar
            salesItems.push(newItem);
            renderReceipt();

            // Limpiar formulario para el siguiente item
            nameInput.value = '';
            quantityInput.value = '1';
            priceInput.value = '';
            nameInput.focus();
        });

        // Inicialización
        window.onload = () => {
            updateDate();
            renderReceipt(); // Muestra el estado inicial (vacío)
        };
        
    </script>
</body>
</html>
