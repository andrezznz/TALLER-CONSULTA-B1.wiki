# Virtual Threads en Java - Resumen Técnico

## 📌 ¿Qué son los Virtual Threads?

Los **Virtual Threads** son un nuevo modelo de hilos ligeros introducido en Java (estable en Java 21) como parte del **Proyecto Loom**. Permiten crear millones de hilos concurrentes de forma eficiente, lo que facilita construir aplicaciones escalables sin cambiar el modelo de programación tradicional basado en `Runnable`, `Callable`, y `ExecutorService`.

---

## ⚙️ Conceptos Clave

- **Virtual Thread vs Platform Thread (Carrier)**:
  - *Platform threads*: están ligados a hilos del sistema operativo.
  - *Virtual threads*: se multiplexan sobre carrier threads, permitiendo miles por cada hilo físico.

- **Bloqueo y Escalabilidad**:
  - Los virtual threads no bloquean el hilo del sistema operativo cuando esperan I/O.
  - Ideales para tareas concurrentes basadas en espera de red o disco.

- **Structured Concurrency**:
  - Modelo jerárquico para gestionar múltiples tareas concurrentes de forma segura y controlada.

---

## ✅ Ventajas

- Altamente escalables (millones de hilos posibles).
- Código más simple que los modelos reactivos.
- Compatibles con APIs existentes.
- Menor uso de recursos que los hilos tradicionales.

## ⚠️ Limitaciones

- No toleran bien bloqueos a nivel nativo (JNI, sockets antiguos).
- No todas las bibliotecas están adaptadas.

---

## 🧩 Casos de Uso Ideales

- Servidores web concurrentes.
- Web crawlers, scraping masivo.
- Microservicios y tareas intensivas en I/O.

---

## 🌍 Comparación con otros lenguajes

| Lenguaje | Modelo Similar |
|---------|----------------|
| Go      | Goroutines     |
| Kotlin  | Coroutines     |
| Erlang  | Lightweight processes |

---

## 💻 Solución de Implementación con `Virtual Threads` y `Runnable` sobre el Ejercicio dado en el Examen:

```java
List<String> urls = Files.readAllLines(Path.of("urls.txt"));
Map<String, Integer> result = new ConcurrentHashMap<>();

List<Thread> threads = new ArrayList<>();

for (String url : urls) {
    Thread t = Thread.ofVirtual().start(() -> {
        try {
            int count = countInternalLinks(url);
            result.put(url, count);
        } catch (Exception e) {
            System.err.println("Error: " + url);
        }
    });
    threads.add(t);
}

for (Thread t : threads) {
    t.join();
}

// Guardar resultados
try (PrintWriter out = new PrintWriter("resultado.txt")) {
    result.forEach((key, value) -> out.println(key + " -> " + value));
}
