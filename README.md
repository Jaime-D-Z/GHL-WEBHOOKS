# HighLevel Webhooks - Guía Completa

Una guía completa para configurar y manejar webhooks de HighLevel (GoHighLevel) para recibir notificaciones en tiempo real.

## 📋 ¿Qué son los Webhooks?

Los webhooks son notificaciones HTTP automáticas que HighLevel envía a tu aplicación cuando ocurren eventos específicos (nuevo contacto, mensaje recibido, cita agendada, etc.).

**Ventajas:**
- ✅ Actualizaciones en tiempo real
- ✅ Reduce necesidad de polling constante
- ✅ Mejor experiencia de usuario
- ✅ Mayor eficiencia de recursos

## 🎯 Eventos Disponibles

### 📞 Contactos
```bash
ContactCreate          # Nuevo contacto creado
ContactUpdate          # Contacto actualizado
ContactDelete          # Contacto eliminado
ContactDndUpdate       # Estado DND (Do Not Disturb) cambiado
```

### 💬 Conversaciones y Mensajes
```bash
ConversationCreate     # Nueva conversación iniciada
ConversationUpdate     # Conversación actualizada
ConversationUnread     # Mensajes no leídos
InboundMessage         # Mensaje recibido
OutboundMessage        # Mensaje enviado
```

### 📅 Calendarios y Citas
```bash
AppointmentCreate      # Cita creada
AppointmentUpdate      # Cita actualizada/modificada
AppointmentDelete      # Cita cancelada
CalendarCreate         # Calendario creado
CalendarUpdate         # Calendario actualizado
```

### 🎯 Oportunidades (Leads)
```bash
OpportunityCreate      # Nueva oportunidad
OpportunityUpdate      # Oportunidad actualizada
OpportunityDelete      # Oportunidad eliminada
OpportunityStatusUpdate # Estado de oportunidad cambiado
```

### 📋 Tareas
```bash
TaskCreate             # Tarea creada
TaskUpdate             # Tarea actualizada
TaskComplete           # Tarea completada
TaskDelete             # Tarea eliminada
```

### 🔄 Workflows y Campañas
```bash
WorkflowComplete       # Workflow completado
CampaignComplete       # Campaña completada
TriggerLinkClick       # Click en link de trigger
```

## 🚀 Configuración Paso a Paso

### 1. Configurar en Developer Marketplace

1. Ve a https://marketplace.gohighlevel.com/
2. Accede a tu aplicación existente
3. En la sección "Webhooks":
   - **Webhook URL**: `https://tu-dominio.com/webhooks/highlevel`
   - **Events**: Selecciona los eventos que necesitas
   - **Secret**: HighLevel genera uno automáticamente (para verificación)

### 2. Configurar URL de Webhook

**Para desarrollo local con ngrok:**
```bash
# Instalar ngrok
npm install -g ngrok

# Exponer puerto local
ngrok http 3000

# Tu webhook URL será:
https://abc123.ngrok.io/webhooks/highlevel
```

**Para producción:**
```bash
# Usar tu dominio real con HTTPS
https://tu-dominio.com/webhooks/highlevel
```

### 3. Estructura de Payload

Todos los webhooks siguen esta estructura:

```json
{
  "type": "ContactCreate",
  "locationId": "location_id_aqui",
  "id": "evento_id_unico",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "data": {
    // Datos específicos del evento
  }
}
```

## 📝 Ejemplos de Payloads

### ContactCreate
```json
{
  "type": "ContactCreate",
  "locationId": "abc123",
  "id": "evt_contact_create_001",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "data": {
    "id": "contact_id_123",
    "email": "nuevo@cliente.com",
    "firstName": "Juan",
    "lastName": "Pérez",
    "phone": "+1234567890",
    "source": "website_form",
    "tags": ["lead", "website"],
    "customFields": {
      "empresa": "Mi Empresa SA"
    }
  }
}
```

### InboundMessage
```json
{
  "type": "InboundMessage",
  "locationId": "abc123",
  "id": "evt_msg_in_001",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "data": {
    "id": "msg_123",
    "conversationId": "conv_456",
    "contactId": "contact_789",
    "body": "Hola, necesito información",
    "direction": "inbound",
    "status": "delivered",
    "messageType": "SMS"
  }
}
```

### AppointmentCreate
```json
{
  "type": "AppointmentCreate",
  "locationId": "abc123",
  "id": "evt_appt_create_001",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "data": {
    "id": "appt_123",
    "contactId": "contact_456",
    "calendarId": "cal_789",
    "title": "Consulta inicial",
    "startTime": "2024-01-20T15:00:00.000Z",
    "endTime": "2024-01-20T16:00:00.000Z",
    "status": "confirmed"
  }
}
```

## 🛠️ Implementación del Endpoint

### Node.js/Express Ejemplo

```javascript
const express = require('express');
const crypto = require('crypto');
const app = express();

// Middleware para verificar webhooks
const verifyWebhook = (req, res, next) => {
    const signature = req.headers['x-highlevel-signature'];
    const webhookSecret = process.env.HL_WEBHOOK_SECRET;
    
    if (!signature || !webhookSecret) {
        return res.status(401).send('Unauthorized');
    }
    
    const body = JSON.stringify(req.body);
    const expectedSignature = crypto
        .createHmac('sha256', webhookSecret)
        .update(body)
        .digest('hex');
    
    if (signature !== `sha256=${expectedSignature}`) {
        return res.status(401).send('Invalid signature');
    }
    
    next();
};

// Endpoint principal para webhooks
app.post('/webhooks/highlevel', verifyWebhook, (req, res) => {
    const { type, locationId, data } = req.body;
    
    console.log(`Webhook recibido: ${type} para location: ${locationId}`);
    
    try {
        // Procesar según el tipo de evento
        switch (type) {
            case 'ContactCreate':
                handleNewContact(data, locationId);
                break;
                
            case 'InboundMessage':
                handleInboundMessage(data, locationId);
                break;
                
            case 'AppointmentCreate':
                handleNewAppointment(data, locationId);
                break;
                
            default:
                console.log(`Evento no manejado: ${type}`);
        }
        
        // Responder siempre 200 para confirmar recepción
        res.status(200).json({ received: true });
        
    } catch (error) {
        console.error('Error procesando webhook:', error);
        res.status(500).json({ error: 'Error interno' });
    }
});

// Manejadores específicos
function handleNewContact(contactData, locationId) {
    console.log('Nuevo contacto:', contactData);
    // Aquí tu lógica: enviar email, actualizar CRM externo, etc.
}

function handleInboundMessage(messageData, locationId) {
    console.log('Mensaje recibido:', messageData);
    // Aquí tu lógica: respuesta automática, notificaciones, etc.
}

function handleNewAppointment(appointmentData, locationId) {
    console.log('Nueva cita:', appointmentData);
    // Aquí tu lógica: calendario externo, recordatorios, etc.
}
```

### Python/Flask Ejemplo

```python
from flask import Flask, request, jsonify
import hmac
import hashlib
import json
import os

app = Flask(__name__)

def verify_webhook_signature(payload, signature, secret):
    """Verificar firma del webhook para seguridad"""
    if not signature or not secret:
        return False
    
    expected_signature = hmac.new(
        secret.encode('utf-8'),
        payload.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    
    return hmac.compare_digest(signature, f"sha256={expected_signature}")

@app.route('/webhooks/highlevel', methods=['POST'])
def handle_webhook():
    # Obtener datos del request
    payload = request.get_data(as_text=True)
    signature = request.headers.get('X-HighLevel-Signature')
    webhook_secret = os.getenv('HL_WEBHOOK_SECRET')
    
    # Verificar firma
    if not verify_webhook_signature(payload, signature, webhook_secret):
        return jsonify({'error': 'Invalid signature'}), 401
    
    # Parsear JSON
    try:
        data = json.loads(payload)
        event_type = data.get('type')
        location_id = data.get('locationId')
        event_data = data.get('data')
        
        print(f"Webhook recibido: {event_type} para location: {location_id}")
        
        # Procesar según tipo de evento
        if event_type == 'ContactCreate':
            handle_new_contact(event_data, location_id)
        elif event_type == 'InboundMessage':
            handle_inbound_message(event_data, location_id)
        elif event_type == 'AppointmentCreate':
            handle_new_appointment(event_data, location_id)
        else:
            print(f"Evento no manejado: {event_type}")
        
        return jsonify({'received': True}), 200
        
    except Exception as e:
        print(f"Error procesando webhook: {e}")
        return jsonify({'error': 'Error interno'}), 500

def handle_new_contact(contact_data, location_id):
    """Manejar nuevo contacto"""
    print(f"Nuevo contacto: {contact_data}")
    # Tu lógica aquí

def handle_inbound_message(message_data, location_id):
    """Manejar mensaje entrante"""
    print(f"Mensaje recibido: {message_data}")
    # Tu lógica aquí

def handle_new_appointment(appointment_data, location_id):
    """Manejar nueva cita"""
    print(f"Nueva cita: {appointment_data}")
    # Tu lógica aquí
```

## 🔒 Verificación de Seguridad

### Verificar Firma HMAC

HighLevel firma todos los webhooks con HMAC-SHA256:

```javascript
// Verificación en Node.js
function verifySignature(payload, signature, secret) {
    const expectedSignature = crypto
        .createHmac('sha256', secret)
        .update(payload, 'utf8')
        .digest('hex');
    
    return signature === `sha256=${expectedSignature}`;
}
```

```python
# Verificación en Python
import hmac
import hashlib

def verify_signature(payload, signature, secret):
    expected_signature = hmac.new(
        secret.encode('utf-8'),
        payload.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    
    return signature == f"sha256={expected_signature}"
```

## 📊 Testing y Debugging

### Herramientas de Testing

```bash
# Usar ngrok para desarrollo local
ngrok http 3000

# Webhook Tester online
https://webhook.site/

# Postman para simular webhooks
curl -X POST https://tu-endpoint.com/webhooks/highlevel \
  -H "Content-Type: application/json" \
  -H "X-HighLevel-Signature: sha256=signature_aqui" \
  -d '{"type":"ContactCreate","data":{"id":"test"}}'
```

### Logging para Debug

```javascript
// Logging completo
app.use('/webhooks/highlevel', (req, res, next) => {
    console.log('Webhook Headers:', req.headers);
    console.log('Webhook Body:', req.body);
    console.log('Timestamp:', new Date().toISOString());
    next();
});
```

## ⚠️ Mejores Prácticas

### 🔒 Seguridad
- ✅ **SIEMPRE** verifica la firma HMAC
- ✅ Usa HTTPS en producción
- ✅ Valida estructura de payload
- ✅ Rate limiting en el endpoint

### 🚀 Performance
- ✅ Responde rápido (< 5 segundos)
- ✅ Procesa de forma asíncrona si es necesario
- ✅ Implementa retry logic para fallos
- ✅ Usa queue system para alto volumen

### 🛡️ Manejo de Errores
```javascript
// Manejo robusto de errores
app.post('/webhooks/highlevel', (req, res) => {
    try {
        // Procesar webhook
        processWebhook(req.body);
        res.status(200).json({ received: true });
    } catch (error) {
        console.error('Error:', error);
        // Responder 200 para evitar reenvíos si error es irreparable
        res.status(200).json({ error: 'Processed with errors' });
    }
});
```

### 🔄 Idempotencia
```javascript
// Evitar procesamiento duplicado
const processedWebhooks = new Set();

app.post('/webhooks/highlevel', (req, res) => {
    const webhookId = req.body.id;
    
    if (processedWebhooks.has(webhookId)) {
        return res.status(200).json({ received: true, duplicate: true });
    }
    
    processedWebhooks.add(webhookId);
    // Procesar webhook...
});
```

## 🚨 Troubleshooting

### Problemas Comunes

| Problema | Síntoma | Solución |
|----------|---------|----------|
| Webhooks no llegan | Sin notificaciones | Verificar URL accesible públicamente |
| Error 401 | Signature invalid | Verificar webhook secret |
| Error 500 | Internal server error | Revisar logs del servidor |
| Timeout | HighLevel reenvía | Optimizar tiempo de respuesta |

### Verificar Conectividad

```bash
# Probar endpoint desde HighLevel
curl -X POST https://tu-dominio.com/webhooks/highlevel \
  -H "Content-Type: application/json" \
  -H "User-Agent: HighLevel-Webhook" \
  -d '{"type":"test","data":{}}'
```

### Debug Headers

HighLevel envía estos headers:
```
Content-Type: application/json
User-Agent: HighLevel-Webhook
X-HighLevel-Signature: sha256=abc123...
```

## 📋 Checklist de Implementación

- [ ] URL de webhook configurada en marketplace
- [ ] Endpoint accesible públicamente (HTTPS)
- [ ] Verificación de firma HMAC implementada
- [ ] Manejo de diferentes tipos de eventos
- [ ] Logging para debugging
- [ ] Respuestas HTTP correctas (200/401/500)
- [ ] Manejo de errores robusto
- [ ] Testing con datos reales
- [ ] Monitoreo y alertas configuradas

## 📚 Casos de Uso Comunes

### 🎯 Marketing Automation
- Nuevos leads → Enviar a CRM externo
- Mensajes → Respuestas automáticas inteligentes
- Tags actualizados → Cambiar segmentos de email

### 📞 Integraciones CRM
- Contactos → Sincronizar con Salesforce/HubSpot
- Citas → Actualizar calendario Google/Outlook
- Oportunidades → Notificar equipo de ventas

### 📊 Analytics y Reporting
- Eventos → Enviar a Google Analytics
- Conversiones → Actualizar dashboards
- Performance → Generar reportes automáticos

## 🔗 Recursos Adicionales

- [Documentación Oficial](https://highlevel.stoplight.io/docs/integrations/webhooks)
- [Developer Marketplace](https://marketplace.gohighlevel.com/)
- [Webhook Tester](https://webhook.site/)
- [ngrok Documentation](https://ngrok.com/docs)

---

**⚠️ Notas Importantes:**
- Webhooks tienen timeout de 30 segundos
- HighLevel reenvía webhooks fallidos hasta 3 veces
- Usa queue systems para procesamiento pesado
- Mantén logs detallados para debugging# GHL-WEBHOOKS
