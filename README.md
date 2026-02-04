# P14 — Servizos Web: Exponher API REST e consumir servizos de compañeiros (BC7)

### Obxectivo

Extender a práctica **P13 — Persistencia en SGBD** convertendo a aplicación nunha **API REST** que expoña as funcionalidades principais da rede social interna.

O obxectivo é que cada equipo:

- **Deseñe e implemente** unha API REST con endpoints documentados.
- **Publique a documentación** da API (formato Swagger ou README estruturado).
- **Consuma a API doutro equipo**, realizando chamadas dende un cliente (no noso caso a túa aplicación web...).
- **Documente o proceso de consumo**: chamadas exitosas, erros atopados, diferenzas entre entornos.

Esta práctica cubre os contidos de **BC7 (Programación de servizos web)**.

---

### 1. Contexto e continuidade

Pártese da aplicación desenvolvida en **P13** (rede social interna con persistencia en SGBD).

A aplicación **mantén a súa interface web actual** (vistas HTML) e **ademais exporá unha API REST** paralela que devolve datos en formato **JSON**.

Cambios principais:

- A aplicación terá **dúas interfaces**: web tradicional (HTML) + API REST (JSON)
- Os endpoints da API permitirán operacións CRUD sobre usuarios e mensaxes
- Implementarase **autenticación mediante token** (JWT, bearer token, API key...)
- Engadirase unha **nova sección na web** para consumir APIs externas

Ademais, cada equipo:

- **Despregará a súa API** nos entornos de **testing** e **production** (públicamente accesibles)
- **Consumirá as APIs de outros dous equipos** de forma cruzada: un en testing e outro en production
- **Documentará** URLs, credenciais e proceso de despliegue e consumo

---

### 2. Parte 1: Exposición da API REST (servidor)

#### 2.1. Endpoints mínimos obrigatorios

A API debe expor **polo menos** os seguintes endpoints:

| **Método** | **Ruta** | **Descrición** | **Auth** |
| --- | --- | --- | --- |
| POST | `/auth/register` | Rexistro de novo usuario | Non |
| POST | `/auth/login` | Login (devolve token) | Non |
| GET | `/messages` | Listar mensaxes publicadas | Non |
| POST | `/messages` | Crear nova mensaxe | Si |
| GET | `/messages/{id}` | Ver unha mensaxe específica | Non |
| POST | `/moderation/{id}/approve` | Aprobar mensaxe (só profesor) | Si + rol |
| POST | `/moderation/{id}/reject` | Rexeitar mensaxe (só profesor) | Si + rol |

**Opcional (bonus):**

- `GET /users/me` → Perfil do usuario autenticado
- `GET /moderation/pending` → Lista de mensaxes pendentes (só profesor)

#### 2.2. Formato de resposta

Todas as respostas deben devolver **JSON** estruturado:

**Éxito:**

```json
{
  "success": true,
  "data": { ... },
  "message": "Operación completada"
}
```

**Erro:**

```json
{
  "success": false,
  "error": "Descrición do erro",
  "code": 400
}
```

#### 2.3. Autenticación

Implementar **autenticación mediante token**:

- Tras facer login exitoso, `/auth/login` devolve un **token** (aleatorio simple, JWT, bearer token, API key...).
- Os endpoints protexidos requiren enviar o token no header:
    
    ```
    Authorization: Bearer {token}
    ```
    
- Validar o token en cada petición protexida.
- Diferenciar entre roles (alumno/profesor) para acceso a `/moderation`.

#### 2.4. Códigos de estado HTTP

Usar códigos de estado HTTP axeitados:

- `200 OK` → Operación exitosa
- `201 Created` → Recurso creado
- `400 Bad Request` → Datos de entrada inválidos
- `401 Unauthorized` → Non autenticado ou token inválido
- `403 Forbidden` → Autenticado pero sen permisos (p.ex. alumno tentando moderar)
- `404 Not Found` → Recurso non atopado
- `500 Internal Server Error` → Erro do servidor

#### 2.5. Convivencia de interface web e API

A aplicación terá **dúas interfaces paralelas**:

| **Tipo** | **Ruta exemplo** | **Devolve** |
| --- | --- | --- |
| Web tradicional | `/messages` | Vista HTML |
| API REST | `/api/messages` | JSON |
| Web tradicional | `/login` | Formulario HTML |
| API REST | `/api/auth/login` | Token en JSON |

**Implementación suxerida:**

Os controladores poden reutilizarse creando métodos que:

- Chaman á mesma lógica de negocio (repositorios, servizos...)
- Deciden se devolver `view()` ou `response()->json()` segundo a ruta

Exemplo:

```php
// Ruta web: GET /messages
public function index() {
    $messages = $this->messageRepo->findAllPublished();
    return view('messages.index', ['messages' => $messages]);
}

// Ruta API: GET /api/messages
public function apiIndex() {
    $messages = $this->messageRepo->findAllPublished();
    return response()->json([
        'success' => true,
        'data' => $messages
    ]);
}
```

---

### 3. Parte 2: Despliegue en entornos

#### 3.1. Publicación da API

Cada equipo debe **despregar a súa API** en dous entornos **públicamente accesibles**:

1. **Entorno de testing**:
    - URL accesible dende Internet (p.ex. [`https://equipo-a-testing.example.com/api`](https://equipo-a-testing.example.com/api))
    - Base de datos con datos de proba reiniciables
    - Logs en modo DEBUG
    - Tokens con expiración curta (1h)
2. **Entorno de production**:
    - URL accesible dende Internet (p.ex. [`https://equipo-a-production.example.com/api`](https://equipo-a-production.example.com/api))
    - Base de datos con datos "reais"
    - Logs en modo ERROR
    - Tokens con expiración longa (24h)

#### 3.2. Coordinación entre equipos

Cada equipo debe **compartir** (mediante unha mensaxe ao profesor que este publicará na Aula Virtual):

- **URL base** da API en testing (p.ex. [`https://equipo-a-testing.example.com/api`](https://equipo-a-testing.example.com/api))
- **URL base** da API en production (p.ex. [`https://equipo-a-production.example.com/api`](https://equipo-a-production.example.com/api))
- **Credenciais de proba** para ambos entornos:
    - Usuario alumno: email + password
    - Usuario profesor: email + password
- **Link á documentación** da API (Swagger UI ou README)

**Prazo límite:** As APIs deben estar **despregadas e documentadas** polo menos **1 semana antes** da data de entrega da práctica, para dar tempo aos compañeiros a atacalas.

#### 4. Parte 3: Documentación da API

---

Cada equipo debe **publicar a documentación** da súa API para que os demais equipos poidan consumila.

**Opcións:**

1. **OpenAPI/Swagger** (recomendado):
    - Xerar ficheiro `openapi.yaml` ou `openapi.json`
    - Expoñer interface Swagger UI en `/docs` ou `/api-docs`
2. **README estruturado** (alternativa mínima):
    - Ficheiro [`API.md`](http://API.md) ou sección no [`README.md`](http://README.md)
    - Por cada endpoint: método HTTP, ruta, parámetros, corpo da petición, resposta exemplo, códigos de estado.

**A documentación debe incluír:**

- URL base da API en **testing** e **production**
- Credenciais de proba (usuario/contrasinal) para testing
- Formato de autenticación (como enviar o token)
- Exemplos de chamadas con `curl` ou similar

---

### 5. Parte 4: Consumo de APIs doutros equipos

Cada equipo será **asignado** para consumir as APIs de **dous equipos diferentes**:

- Un equipo en **entorno de testing**
- Outro equipo en **entorno de production**

A asignación será **cruzada** para que todos ataquen e sexan atacados.

#### 5.1. Consumo dende a propia aplicación web

Engadir unha **nova sección na interface web** (p.ex. "Explorador de APIs externas" ou "APIs de outros equipos") que permita:

**1. Configurar a conexión:**

- Formulario para introducir:
    - URL base da API (p.ex. [`http://compañeiro.test/api`](http://compañeiro.test/api))
    - Credenciais de proba (email/password)
- Botón "Conectar" que:
    - Fai `POST /api/auth/login` á API externa
    - Garda o token recibido (en sesión ou variable)
    - Mostra mensaxe de conexión exitosa ou erro

**2. Listar mensaxes da API externa:**

- Botón "Ver mensaxes" que:
    - Fai `GET /api/messages` á API do outro equipo
    - Usa o token obtido no paso anterior
    - Mostra os resultados nunha táboa ou lista na propia web
    - Mostra tamén o JSON "en bruto" recibido (opcional pero útil)

**3. Crear mensaxe na API externa (opcional):**

- Formulario que:
    - Envía `POST /api/messages` á API do outro equipo
    - Usa o token de autenticación
    - Mostra o resultado da operación (éxito/erro)

**Implementación técnica:**

Usar **cURL** ou **Guzzle** (cliente HTTP para PHP) para facer as peticións á API externa.

**Exemplo básico con cURL:**

```php
// Login na API externa
$ch = curl_init('http://compañeiro.test/api/auth/login');
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
    'email' => $email,
    'password' => $password
]));
curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$response = curl_exec($ch);
$data = json_decode($response, true);
$token = $data['token'] ?? null;

// Listar mensaxes da API externa
$ch = curl_init('http://compañeiro.test/api/messages');
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    'Authorization: Bearer ' . $token,
    'Accept: application/json'
]);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$response = curl_exec($ch);
$messages = json_decode($response, true);
```

**Exemplo con Guzzle (recomendado, máis limpo):**

```php
use GuzzleHttp\Client;

$client = new Client(['base_uri' => 'http://compañeiro.test/api']);

// Login
$response = $client->post('/auth/login', [
    'json' => ['email' => $email, 'password' => $password]
]);
$token = json_decode($response->getBody())->token;

// Listar mensaxes
$response = $client->get('/messages', [
    'headers' => ['Authorization' => 'Bearer ' . $token]
]);
$messages = json_decode($response->getBody())->data;
```

#### 5.2. Documentación e script externo

Ademais da interface web, entregar un **Informe breve** (2-3 páxinas, ficheiro [`CONSUMO.md`](http://CONSUMO.md)) con:

- **APIs consumidas**: nomes dos integrantes de ambos equipos
- **Capturas da interface web** consumindo ambas APIs (conexión + listado de mensaxes)
- **Comparativa entre entornos**:
    - Diferenzas de velocidade de resposta
    - Diferenzas nos datos (proba vs "reais")
    - Diferenzas na expiración de tokens
    - Calquera outro aspecto diferente
- **Problemas atopados** e como se resolveron
- **Valoración da documentación** de ambas APIs (clara, incompleta, confusa...)
- **Coordinación co resto de equipos**: dificultades, prazos, comunicación...

---

### 6. Configuración de entornos

**Os equipos xa teñen configurados** os entornos **development**, **testing** e **production** dende **P8/P9**.

Nesta práctica, o enfoque cambia:

- **Development**: Segue sendo local, para desenvolvemento rápido
- **Testing** e **Production**: Agora deben ser **públicamente accesibles** para que outros equipos poidan atacalos

**Diferenzas esperadas entre entornos:**

| **Aspecto** | **Testing** | **Production** |
| --- | --- | --- |
| Datos | Datos de proba, reiniciables | Datos "reais" |
| Tokens | Expiración curta (1h) | Expiración longa (24h-7d) |
| Logs | Nivel DEBUG | Nivel ERROR |

No [`README.md`](http://README.md) debe indicarse:

- URL base para cada entorno ([`http://localhost:8000/api`](http://localhost:8000/api) en dev, [`http://testing.example.com/api`](http://testing.example.com/api) en testing...)
- Script de reinicio de datos en testing

---

### 7. Requisitos técnicos BC7

- **Exposición de servizo web**:
    - Endpoints RESTful con verbos HTTP adecuados (GET, POST, PUT/PATCH, DELETE opcional)
    - Respostas en formato JSON
    - Códigos de estado HTTP coherentes
- **Autenticación e seguridade**:
    - Implementación de autenticación mediante token
    - Validación de entradas (evitar SQL injection, XSS...)
    - Control de acceso por roles (profesor/alumno)
- **Documentación da interface**:
    - Documentación publicada (OpenAPI ou README estruturado)
    - Exemplos de chamadas funcionais
- **Consumo de servizo alleo**:
    - Script ou colección de chamadas
    - Evidencia de chamadas exitosas en ambos entornos
    - Informe de consumo

---

### 8. Entregables da práctica

1. **Código fonte actualizado** de P13 con endpoints da API REST.
2. **URLs de despliegue** (no [README.md](http://README.md)):
    - URL da API en testing
    - URL da API en production
    - Credenciais de proba para ambos entornos
    - Instrucións de despliegue (como se despregou)
3. **Documentación da API**:
    - Ficheiro `openapi.yaml` + interface Swagger, ou ben
    - Ficheiro [`API.md`](http://API.md) con documentación estruturada
4. **Nova sección "Explorador de APIs"** na interface web:
    - Páxina/ruta (p.ex. `/api-explorer`) que permite:
        - Configurar conexión a API externa (formulario con URL + credenciais)
        - Listar mensaxes da API do outro equipo
        - Ver os datos JSON recibidos
    - Código PHP que usa **cURL ou Guzzle** para consumir APIs externas
5. **Informe de consumo**:
    - Ficheiro [`CONSUMO.md`](http://CONSUMO.md) con:
        - **Dúas APIs consumidas** (equipos + integrantes)
        - Chamadas realizadas a ambas (testing + production)
        - Comparativa entre entornos e entre equipos
        - Problemas e solucións
        - Valoración da documentación de ambas
        - Valoración da coordinación
6. [**`README.md`](http://README.md) actualizado** con:
    - **URLs dos entornos despregados** (testing, production)
    - **Credenciais de proba** para ambos entornos
    - **Link á documentación da API** (Swagger UI ou [API.md](http://API.md))
    - **Equipos asignados** para consumo (quen atacaches)

---

### 9. Asignación de equipos (cruzada)

#### Contexto dos equipos

Nesta práctica traballan **8 equipos totalmente distintos** (con integrantes diferentes):

- **3 equipos de Desarrollo** (A, B, C): Son os que fan a práctica, desenvolven a API.
- **3 equipos de Testing** (1, 2, 3): Despliegan as APIs en entorno de testing.
- **2 equipos de Producción** (X, Y): Despliegan as APIs en entorno de producción.

#### Como funciona o fluxo de traballo

**1. Desenvolvemento:**

Cada equipo de desarrollo (A, B, C) desenvolve a súa propia API no seu entorno local.

**2. Despliegue:**

Cada equipo de desarrollo pásalle o seu código a:

- Un equipo de testing → que o desprega nun entorno de testing público
- Un equipo de producción → que o desprega nun entorno de producción público

**3. Ataque cruzado:**

Dende o seu entorno de desarrollo local, cada equipo ataca ás APIs de **outros dous equipos de desarrollo**:

- Unha API despregada en testing
- Outra API despregada en producción

#### Asignación específica

**Táboa de desplegamento:**

Quen desprega o código de cada equipo de desarrollo:

| **Equipo de Desarrollo** | **Desprega en Testing** | **Desprega en Producción** |
| --- | --- | --- |
| Equipo 1 | Equipo de Testing 1 | Equipo de Producción 1 |
| Equipo 2 | Equipo de Testing 2 | Equipo de Producción 2 |
| Equipo 3 | Equipo de Testing 3 | Equipo de Producción 2 |

**Táboa de ataques:**

Quen ataca a quen (dende o entorno de desarrollo local):

| **Equipo que ataca** | **Ataca en Testing á API de...** | **Ataca en Producción á API de...** |  |
| --- | --- | --- | --- |
| Equipo Desarrollo 1 | Equipo Desarrollo 2 | Equipo Desarrollo 3 |  |
| Equipo Desarrollo 2 | Equipo Desarrollo 3 | Equipo Desarrollo 1 |  |
| Equipo Desarrollo 3 | Equipo Desarrollo 1 | Equipo Desarrollo 2 |  |

#### Exemplo concreto: Equipo de Desarrollo 1

1. **O Equipo de Desarrollo 1 desenvolve** a súa API no seu local.
2. **O Equipo de Desarrollo 1  pásalle o código** a:
    - Equipo de Testing 1 → desprega en testing e publica URL: [https://testing1.example.com/api](https://testing1.example.com/api)
    - Equipo de Producción 1 → desprega en producción e publica URL: [https://prodX.example.com/api](https://prodX.example.com/api)
3. **O Equipo de Desarrollo 1 ataca** (dende o seu local):
    - A API do Equipo de Desarrollo 2 en testing (despregada polo Equipo de Testing 2)
    - A API do Equipo de Desarrollo 3 en producción (despregada polo Equipo de Producción 2)
4. **A API do Equipo de Desarrollo 1 é atacada** por:
    - Equipo de Desarrollo 3 → ataca en testing (URL despregada polo Equipo de Testing 1)
    - Equipo de Desarrollo 2 → ataca en producción (URL despregada polo Equipo de Producción 2)

#### Resumo

- **3 equipos de desarrollo** fan a práctica completa.
- **3 equipos de testing + 2 de producción** só despliegan o código que lles pasan.
- Cada equipo de desarrollo **desenvolve, desprega (mediante outros equipos) e ataca** (a APIs doutros equipos de desarrollo).
- Todos os equipos de desarrollo **son atacados** por outros dous equipos de desarrollo.

---

### 10. Criterios de avaliación (P14)

| **Criterio** | **Peso** | **Detalles** |
| --- | --- | --- |
| **Exposición da API REST** | 30% | Endpoints correctos, JSON, códigos HTTP, autenticación, convivencia con interface web |
| **Despliegue en entornos** | 15% | API despregada e accesible en testing + production, URLs funcionais, credenciais compartidas a tempo |
| **Documentación da API** | 15% | Clara, completa, con exemplos funcionais, compartida cos compañeiros |
| **Consumo desde a web** | 25% | Interface "Explorador de APIs" funcional que consume APIs dos dous equipos asignados usando cURL/Guzzle |
| **Informe de consumo** | 5% | Informe comparativo con análise, capturas, problemas atopados e valoración da coordinación |
| **Seguridade e validación** | 10% | Validación de entradas, tokens, control de acceso por roles, diferenzas de seguridade entre entornos |

**Total:** 100% (nota de 0 a 10).

---

**IMPORTANTE:** Se a API non está **despregada e accesible** nos dous entornos antes do prazo límite, penalízase con **-2 puntos** na nota final (afecta aos compañeiros).

---

### 10. Guía suxerida de traballo

1. Partir do código funcional de P13.
2. Crear os endpoints da API REST (empezar por `/auth/login` e `/messages`).
3. Implementar autenticación mediante token.
4. Probar a API localmente con Postman ou curl.
5. **Despregar a API en testing** (público).
6. **Despregar a API en production** (público).
7. Documentar a API (OpenAPI ou README).
8. **Compartir URLs + credenciais + documentación** cos compañeiros (prazo!).
9. **Agardar asignación de equipos**.
10. Ler a documentación das **dúas APIs asignadas**.
11. Crear "Explorador de APIs" na propia web.
12. Crear script de consumo externo e realizar chamadas a ambas APIs.
13. Documentar o proceso de consumo no informe comparativo.
14. Facer última pasada de probas antes de entregar.

---

### 11. Recursos útiles

- **JWT en PHP:** [https://github.com/firebase/php-jwt](https://github.com/firebase/php-jwt)
- **OpenAPI/Swagger:** [https://swagger.io/specification/](https://swagger.io/specification/)
- **Postman:** [https://www.postman.com/](https://www.postman.com/)
- **Thunder Client** (extensión VSCode): alternativa lixeira a Postman
- **curl cheatsheet:** [https://devhints.io/curl](https://devhints.io/curl)
- **Guzzle (cliente HTTP PHP):** [https://docs.guzzlephp.org](https://docs.guzzlephp.org)
- **Despliegue gratuíto:** [https://railway.app](https://railway.app), [https://render.com](https://render.com), [https://fly.io](https://fly.io)
