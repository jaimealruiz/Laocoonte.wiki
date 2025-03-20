<html>
<body>
<!--StartFragment--><p data-start="311" data-end="406"><strong data-start="311" data-end="406">LAOCOONTE: IDS para Detección de Anomalías en Tráfico de Red usando Autoencoder CNN 1D y One-Class SVM</strong></p>
<hr data-start="455" data-end="458">
<h2 data-start="460" data-end="483">📌 1. Introducción</h2>
<p data-start="485" data-end="784"><strong data-start="485" data-end="498">Objetivo:</strong><br data-start="498" data-end="501">
El proyecto tiene por objetivo detectar eficientemente anomalías en tráfico de red (principalmente ataques DDoS), combinando un Autoencoder Convolucional (CNN 1D) para extracción efectiva de características latentes y un clasificador One-Class SVM para identificar patrones anómalos.</p>
<p data-start="786" data-end="917"><strong data-start="786" data-end="801">Motivación:</strong><br data-start="801" data-end="804">
Reducir falsos positivos (alarmas innecesarias) y mejorar la precisión y recall en detección de ataques críticos.</p>
<hr data-start="919" data-end="922">
<h2 data-start="924" data-end="954">🛠️ 2. Fases del Proyecto</h2>
<h3 data-start="956" data-end="1008">🔹 <strong data-start="963" data-end="1008">2.1 Selección y Procesamiento del Dataset</strong></h3>
<p data-start="1010" data-end="1034"><strong data-start="1010" data-end="1032">Dataset utilizado: CICIDS2017</strong></p>
<ul data-start="1035" data-end="1278">
<li data-start="1035" data-end="1092">Tráfico etiquetado con eventos benignos y diferentes ataques.</li>
<li data-start="1093" data-end="1190">Eliminación de columnas irrelevantes:
<ul data-start="1135" data-end="1190">
<li data-start="1135" data-end="1157">IP de origen/destino</li>
<li data-start="1160" data-end="1190">Timestamp (marcas de tiempo)</li>
</ul>
</li>
<li data-start="1191" data-end="1278">Selección y normalización de características numéricas relevantes (<strong data-start="1260" data-end="1276">MinMaxScaler</strong>).</li>
</ul>
<p data-start="1280" data-end="1307"><strong data-start="1280" data-end="1305">División del dataset:</strong></p>
<ul data-start="1308" data-end="1505">
<li data-start="1308" data-end="1379"><code data-start="1310" data-end="1319">X_train</code>: tráfico benigno (normal) para entrenar Autoencoder y OCSVM</li>
<li data-start="1380" data-end="1445"><code data-start="1382" data-end="1389">X_val</code>: para validar y ajustar hiperparámetros del Autoencoder</li>
<li data-start="1446" data-end="1505"><code data-start="1448" data-end="1464">X_test, y_test</code>: evaluar métricas finales de rendimiento</li>
</ul>
<hr data-start="1507" data-end="1510">
<h3 data-start="1512" data-end="1581">🔹 <strong data-start="1519" data-end="1581">2.2 Diseño del Autoencoder CNN 1D (Iteraciones Detalladas)</strong></h3>
<p data-start="1583" data-end="1608"><strong data-start="1583" data-end="1608">Versión inicial (v0):</strong></p>
<ul data-start="1609" data-end="1794">
<li data-start="1609" data-end="1670">Arquitectura básica: Capas Conv1D sin mucha regularización.</li>
<li data-start="1671" data-end="1749">Resultados iniciales aceptables, pero con alta superposición en PCA y t-SNE.</li>
<li data-start="1750" data-end="1794">Necesidad evidente de ajustes adicionales.</li>
</ul>
<p data-start="1796" data-end="1815"><strong data-start="1796" data-end="1815">Versión 1 (v1):</strong></p>
<ul data-start="1816" data-end="1977">
<li data-start="1816" data-end="1882">Añadido BatchNormalization, Dropout (0.2), activación LeakyReLU.</li>
<li data-start="1883" data-end="1926">Mejora leve en PCA; poca mejora en t-SNE.</li>
<li data-start="1927" data-end="1977">Resultados más estables, pero aún insuficientes.</li>
</ul>
<p data-start="1979" data-end="1998"><strong data-start="1979" data-end="1998">Versión 2 (v2):</strong></p>
<ul data-start="1999" data-end="2211">
<li data-start="1999" data-end="2068">Incremento en complejidad: capas adicionales y aumento del Dropout.</li>
<li data-start="2069" data-end="2154">PCA mostró separación considerablemente mejorada, t-SNE sin cambios significativos.</li>
<li data-start="2155" data-end="2211">Decisión: mantener dirección hacia más regularización.</li>
</ul>
<p data-start="2213" data-end="2232"><strong data-start="2213" data-end="2232">Versión 3 (v3):</strong></p>
<ul data-start="2233" data-end="2431">
<li data-start="2233" data-end="2330">Regularización intensificada: Dropout en 0.3 constante y BatchNormalization en todas las capas.</li>
<li data-start="2331" data-end="2431">Resultados más consistentes y agrupados en PCA, aunque con ligeras superposiciones aún existentes.</li>
</ul>
<p data-start="2433" data-end="2468"><strong data-start="2433" data-end="2468">Versión 4 (v4, versión actual):</strong></p>
<ul data-start="2469" data-end="2693">
<li data-start="2469" data-end="2525">Reducción drástica de dimensionalidad latente (8 → 4).</li>
<li data-start="2526" data-end="2584">Regularización L2 añadida (kernel_regularizer=l2(1e-4)).</li>
<li data-start="2585" data-end="2649">Learning rate dinámico (ExponentialDecay + ReduceLROnPlateau).</li>
<li data-start="2650" data-end="2693">Añadido SSIM como métrica complementaria.</li>
</ul>
<p data-start="2695" data-end="2728">Resultados v4 (última ejecución):</p>
<ul data-start="2730" data-end="3064">
<li data-start="2730" data-end="2817"><strong data-start="2732" data-end="2743">PCA v4:</strong> Mejor separación latente hasta ahora.<br data-start="2781" data-end="2784">
<div></div></li>
<li data-start="2818" data-end="2925"><strong data-start="2820" data-end="2833">t-SNE v4:</strong> Sin mejora significativa (sigue siendo desafío).<br data-start="2882" data-end="2885">
<div></div></li>
<li data-start="2926" data-end="3064"><strong data-start="2928" data-end="2972">Histograma de errores de reconstrucción:</strong><br data-start="2972" data-end="2975">
<div></div></li>
</ul>
<hr data-start="3066" data-end="3069">
<h3 data-start="3071" data-end="3138">🔹 <strong data-start="3078" data-end="3138">2.3 Evaluación inicial del Autoencoder (versión inicial)</strong></h3>
<p data-start="3140" data-end="3159">Métricas iniciales:</p>
<ul data-start="3160" data-end="3273">
<li data-start="3160" data-end="3226">Precision: 86.8%, Recall: 73.3%, F1-Score: 79.5%, AUC-ROC: 81.4%</li>
<li data-start="3227" data-end="3273">Problema: Muchos falsos positivos iniciales.</li>
</ul>
<p data-start="3275" data-end="3386">Decisión tomada:<br data-start="3291" data-end="3294">
Complementar la técnica con One-Class SVM para mejorar precisión y reducir falsos positivos.</p>
<hr data-start="3388" data-end="3391">
<h2 data-start="3393" data-end="3461">📊 <strong data-start="3399" data-end="3461">3. Implementación del Pipeline Autoencoder + One-Class SVM</strong></h2>
<p data-start="3463" data-end="3627"><strong data-start="3463" data-end="3480">Idea central:</strong><br data-start="3480" data-end="3483">
Usar embeddings latentes generados por el encoder del autoencoder como input para entrenar un One-Class SVM (entrenado sólo con tráfico normal).</p>
<h3 data-start="3629" data-end="3663">Resultados híbridos iniciales:</h3>
<div class="overflow-x-auto contain-inline-size">
Métrica | Resultado
-- | --
Precisión anomalías | 99%
Recall | 70%
F1-Score | 82.1%
AUC-ROC | 83.2%

</div>
<p data-start="5693" data-end="5769">Conclusión actual:<br data-start="5711" data-end="5714">
Precisión excelente (100%), recall aún mejorable (63%).</p>
<hr data-start="5771" data-end="5774">
<h2 data-start="5776" data-end="5830">🔧 <strong data-start="5782" data-end="5830">6. Estrategia actual y Decisiones Pendientes</strong></h2>
<h3 data-start="5832" data-end="5859">Estrategia actualizada:</h3>
<ul data-start="5860" data-end="6028">
<li data-start="5860" data-end="5965">Optimizar OCSVM a través de búsqueda exhaustiva de hiperparámetros (<code data-start="5930" data-end="5934">nu</code>, <code data-start="5936" data-end="5943">gamma</code>) para mejorar recall.</li>
<li data-start="5966" data-end="6028">Mantener evaluación constante mediante PCA, t-SNE y AUC-ROC.</li>
</ul>
<h3 data-start="6030" data-end="6062">Próximos pasos prioritarios:</h3>
<ul data-start="6063" data-end="6240">
<li data-start="6063" data-end="6129">Finalizar búsqueda sistemática de hiperparámetros para el OCSVM.</li>
<li data-start="6130" data-end="6180">Validar resultados finales del modelo combinado.</li>
<li data-start="6181" data-end="6240">Implementar validación cruzada para robustez estadística.</li>
</ul>
<hr data-start="6242" data-end="6245">
<h2 data-start="6247" data-end="6290">🚩 <strong data-start="6253" data-end="6290">7. Retos Pendientes Identificados</strong></h2>
<ul data-start="6292" data-end="6488">
<li data-start="6292" data-end="6337">Aumentar recall manteniendo precisión alta.</li>
<li data-start="6338" data-end="6411">Optimizar visualización t-SNE para mejor análisis visual del embedding.</li>
<li data-start="6412" data-end="6488">Asegurar robustez del modelo ante diferentes tipos de anomalías y ataques.</li>
</ul>
<hr data-start="6490" data-end="6493">
<h2 data-start="6495" data-end="6550">📅 <strong data-start="6501" data-end="6550">8. Estado actual del proyecto (al 19/03/2025)</strong></h2>
<ul data-start="6552" data-end="6723">
<li data-start="6552" data-end="6593">Autoencoder optimizado hasta versión 4.</li>
<li data-start="6594" data-end="6655">Hiperparámetros del OCSVM actualmente en ajuste exhaustivo.</li>
<li data-start="6656" data-end="6723">Próximamente evaluación completa y definitiva del pipeline final.</li>
</ul>
<hr data-start="6725" data-end="6728">
<h2 data-start="6730" data-end="6767">🖼️ <strong data-start="6737" data-end="6767">9. Galería visual resumida</strong></h2>
<ul data-start="6769" data-end="6885">
<li data-start="6769" data-end="6833">Visualizaciones PCA y t-SNE para todas las versiones (v0 a v4)</li>
<li data-start="6834" data-end="6885">Histograma de errores de reconstrucción versión 4</li></ul><!--EndFragment-->
</body>
</html>