![image.png](https://github.com/oititec/liveness-js-example/blob/main/assets/img/certiface-header.png)

# CertiFace para JavaScript

Este repositório contém o processo de liveness em 2D, 3D, envio de documentos e guia rápido de atualização.

Para visualizar a documentação de cada módulo, utilize os links abaixo:

- [Visão geral](https://github.com/oititec/liveness-js-example/blob/main/home/README.md)
- [Liveness 2D](https://github.com/oititec/liveness-js-example/blob/main/liveness-2d/README.md)
- [Liveness 3D](https://github.com/oititec/liveness-js-example/blob/main/liveness-3d/README.md)
- [Liveness 3D Facetec v10](https://github.com/oititec/liveness-js-example/blob/main/facetec-v10/README.md)
- [Envio de documentos](https://github.com/oititec/liveness-js-example/blob/main/send-documents/README.md)

---

## Changelog Liveness 3D

- [Guia rápido de atualização](https://github.com/oititec/liveness-js-example/blob/main/update-guide/README.md)

### [Fortface SDK: 2.9.2](https://github.com/oititec/liveness-js-example/blob/main/src/fortface/README.md)

_data: 16/12/2026_

### [Fortface SDK: 2.9.1](https://github.com/oititec/liveness-js-example/blob/main/src/fortface/README.md)

_data: 15/12/2026_

### [Fortface SDK: 2.5.0](https://github.com/oititec/liveness-js-example/blob/main/src/fortface/README.md)

_data: 24/07/2026_

- Nova implementação de liveness 3D com Fortface versão 2.5.0

### [Iproov SDK: 6.1.1](https://github.com/oititec/liveness-js-example/blob/main/liveness-iproov/README.md)

_data: 26/05/2026_

- Atualização nas mensagens de orientação ao usuário em casos de falha na validação
- Ao falhar em uma tentativa, serão retornadas três mensagens orientando o usuário antes da tentativa seguinte
- [Consulte também a documentação da Iproov](https://github.com/iProov/web)

### [FaceTec SDK: 10.0.42](https://github.com/oititec/liveness-js-example/tree/main/assets/js/10.0.42)

_data: 29/04/2026_

- Nova implementação de liveness 3D com o SDK web da Facetec versão 10.0.42

### [Iproov SDK: 6.0.2](https://github.com/oititec/liveness-js-example/blob/main/liveness-iproov/README.md)

_data: 11/03/2026_

- Corrigido um bug introduzido na versão 6.0.0, em que um evento error com o feedback integration_unloaded era disparado antes do evento permission_denied. Isso ocorria quando o SDK era carregado após a permissão da câmera já ter sido negada.
-Corrigido um problema de compatibilidade com páginas web que substituíam a API fetch.
- [Consulte também a documentação da Iproov](https://github.com/iProov/web)

### [Liveness 3D Iproov](https://github.com/oititec/liveness-js-example/blob/main/liveness-iproov/README.md)

_data: 25/11/2025_

- Exibição das mensagens de falha e erros do SDK da iProov para mais acertividade
- Mais orientações iniciais ao usuários
- Consulte a documentação completa da implementação do Liveness 3D no link acima
- [Consulte também a documentação da Iproov](https://github.com/iProov/web)

### [Iproov SDK: 5.5.0](https://github.com/oititec/liveness-js-example/blob/main/src/app/iproov/README.md)

_data: 04/11/2025_
- Melhorias de segurança
- Ajustes para alguns problemas de câmera específicos com o navegador Chrome no desktop
- [Consulte também a documentação da Iproov](https://github.com/iProov/web)

### [FaceTec SDK: 9.7.136](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.7.136)

_data: 22/07/2026_
- Aprimoramentos nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças relacionadas à IA generativa.
- Melhorias na taxa de sucesso e na compatibilidade com dispositivos.
- Melhorias de desempenho e velocidade.
- Aprimoramentos na precisão do OCR.
- Atualização e aprimoramento dos modelos oficiais de OCR.
- Melhoria da precisão do OCR para a maioria dos tipos de documentos.

_data: 20/07/2026_
- Aprimoramentos nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças relacionadas à IA generativa.
- Melhorias na taxa de sucesso e na compatibilidade com dispositivos.
- Melhorias de desempenho e velocidade.
- Aprimoramentos na precisão do OCR.
- Atualização e aprimoramento dos modelos oficiais de OCR.
- Melhoria da precisão do OCR para a maioria dos tipos de documentos.

_data: 18/05/2026_
- Melhorias nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças de IA generativa.
- Melhorias na taxa de sucesso e na compatibilidade com dispositivos.
- Melhorias no desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualização/aprimoramento dos modelos oficiais de OCR.
- Aprimoramento da precisão do OCR para a maioria dos tipos de documentos.

_data: 16/03/2026_
- Melhorias nas Verificações de Injeção de Vídeo no Lado do Dispositivo e no Lado do Servidor para mitigar Ameaças de IA Generativa.
- Melhorias na Taxa de Sucesso e Compatibilidade com Dispositivos.
- Melhorias no Desempenho/Velocidade.
- Melhorias na Precisão do OCR (Reconhecimento Óptico de Caracteres).
- Atualização/Melhora dos Modelos Oficiais de OCR.
- Melhorar a Precisão do OCR para a maioria dos Tipos de Documento.

_data: 22/01/2026_
- Melhorias nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças de IA generativa.
- Melhorias na taxa de sucesso e na compatibilidade com dispositivos.
- Melhorias no desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualização/aprimoramento dos modelos oficiais de OCR.
- Aprimoramento da precisão do OCR para a maioria dos tipos de documentos.

_data: 08/12/2025_
- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os clientes e parceiros da FaceTec.
- Não há alterações significativas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão 9.6.x para a versão 9.7.x são realizadas exatamente como as atualizações da versão 9.6.x.
- Consulte o Guia de Atualização da versão 9.7 para obter mais informações.
- Melhorias na taxa de sucesso e na compatibilidade com dispositivos.
- Melhorias de desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualização/Aprimoramento dos modelos oficiais de OCR.
- Melhorias na estabilidade e no gerenciamento de memória.
- Aprimoramento da precisão do OCR para a maioria dos tipos de documentos.
- Aprimoramentos nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças de IA generativa.
- Impõe um esquema de cores opaco para todos os elementos da interface do usuário/experiência do usuário da FaceTec, exceto a sobreposição externa.

_data: 10/11/2025_
- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os clientes e parceiros da FaceTec.
- Não há alterações significativas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão 9.6.x para a versão 9.7.x são realizadas exatamente como as atualizações da versão 9.6.x.
- Consulte o Guia de Atualização da versão 9.7 para obter mais informações.
- Melhorias na taxa de sucesso e na compatibilidade com dispositivos.
- Melhorias de desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualização/Aprimoramento dos modelos oficiais de OCR.
- Melhorias na estabilidade e no gerenciamento de memória.
- Aprimoramento da precisão do OCR para a maioria dos tipos de documentos.
- Aprimoramentos nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças de IA generativa.
- Impõe um esquema de cores opaco para todos os elementos da interface do usuário/experiência do usuário da FaceTec, exceto a sobreposição externa.


_data: 20/10/2025_
- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os clientes e parceiros da FaceTec.
- Não há alterações drásticas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão 9.6.x para a versão 9.7.x são realizadas exatamente como as atualizações da versão 9.6.x.
- Consulte o Guia de Atualização da versão 9.7 para obter mais informações.
- Melhorias na taxa de sucesso e na compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualização/aprimoramento dos modelos oficiais de OCR.
- Melhorias na estabilidade e no gerenciamento de memória.
- Melhoria na precisão do OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo do lado do dispositivo e do servidor para mitigar ameaças de IA generativa.
- Aplica um esquema de cores opaco para todos os elementos de UI/UX da FaceTec, exceto a sobreposição externa.

_data: 13/10/2025_
- A v9.7 foi lançada! A v9.7 foi implementada em fases e agora está amplamente disponível para todos os Clientes e Parceiros da FaceTec.
- Não há mudanças drásticas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da v9.6.x para a v9.7.x são realizadas exatamente como as atualizações da v9.6.x.
- Consulte o Guia de Atualização da v9.7 para obter mais informações.
- Melhorias na Taxa de Sucesso e na Compatibilidade de Dispositivos.
- Melhorias de Desempenho/Velocidade.
- Melhorias na Precisão do OCR.
- Atualização/Aprimoramento dos Modelos Oficiais de OCR.
- Melhorias na Estabilidade e no Gerenciamento de Memória.
- Melhoria na Precisão do OCR para a maioria dos Tipos de Documentos.
- Melhorias nas Verificações de Injeção de Vídeo do Dispositivo e do Servidor para mitigar Ameaças de IA Generativa.
- Aplica um esquema de cores opacas para todos os elementos de UI/UX do FaceTec, exceto a sobreposição externa.

_data: 23/09/2025_
- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os clientes e parceiros da FaceTec.
- Não há alterações drásticas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão 9.6.x para a versão 9.7.x são realizadas exatamente como as atualizações da versão 9.6.x.
- Consulte o Guia de Atualização da versão 9.7 para obter mais informações.
- Melhorias na taxa de sucesso e na compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualização/aprimoramento dos modelos oficiais de OCR.
- Melhorias na estabilidade e no gerenciamento de memória.
- Melhoria na precisão do OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo do lado do dispositivo e do servidor para mitigar ameaças de IA generativa.
- Aplica um esquema de cores opaco para todos os elementos de UI/UX da FaceTec, exceto a sobreposição externa.


_data: 19/08/2025_

- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os Clientes e Parceiros da FaceTec.
- Não há alterações significativas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão 9.6.x para a versão 9.7.x são realizadas exatamente como as atualizações da versão 9.6.x.
- Consulte o Guia de Atualização da versão 9.7 para obter mais informações.
- Melhorias na Taxa de Sucesso e na Compatibilidade de Dispositivos.
- Melhorias de Desempenho/Velocidade.
- Melhorias na Precisão do OCR.
- Atualização/Aprimoramento dos Modelos Oficiais de OCR.
- Melhorias na Estabilidade e no Gerenciamento de Memória.
- Melhoria na Precisão do OCR para a maioria dos Tipos de Documentos.
- Melhorias nas Verificações de Injeção de Vídeo do Lado do Dispositivo e do Lado do Servidor para mitigar Ameaças de IA Generativa.
- Aplica um Esquema de Cores Opaco para todos os Elementos de UI/UX da FaceTec, exceto a Sobreposição Externa.

_data: 13/08/2025_

- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os Clientes e Parceiros da FaceTec.
- Não há alterações significativas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão 9.6.x para a versão 9.7.x são realizadas exatamente como as atualizações da versão 9.6.x.
- Consulte o Guia de Atualização da versão 9.7 para obter mais informações.
- Melhorias na Taxa de Sucesso e na Compatibilidade de Dispositivos.
- Melhorias de Desempenho/Velocidade.
- Melhorias na Precisão do OCR.
- Atualização/Aprimoramento dos Modelos Oficiais de OCR.
- Melhorias na Estabilidade e no Gerenciamento de Memória.
- Melhoria na Precisão do OCR para a maioria dos Tipos de Documentos.
- Melhorias nas Verificações de Injeção de Vídeo do Lado do Dispositivo e do Lado do Servidor para mitigar Ameaças de IA Generativa.
- Aplica um Esquema de Cores Opaco para todos os Elementos de UI/UX da FaceTec, exceto a Sobreposição Externa.

_data: 29/07/2025_

- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os Clientes e Parceiros da FaceTec.
- Não há alterações significativas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão 9.6.x para a versão 9.7.x são realizadas exatamente como as atualizações da versão 9.6.x.
- Consulte o Guia de Atualização da versão 9.7 para obter mais informações.
- Melhorias na Taxa de Sucesso e na Compatibilidade de Dispositivos.
- Melhorias de Desempenho/Velocidade.
- Melhorias na Precisão do OCR.
- Atualização/Aprimoramento dos Modelos Oficiais de OCR.
- Melhorias na Estabilidade e no Gerenciamento de Memória.
- Melhoria na Precisão do OCR para a maioria dos Tipos de Documentos.
- Melhorias nas Verificações de Injeção de Vídeo do Lado do Dispositivo e do Lado do Servidor para mitigar Ameaças de IA Generativa.
- Aplica um Esquema de Cores Opaco para todos os Elementos de UI/UX da FaceTec, exceto a Sobreposição Externa.

_data: 23/06/2025_

- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os clientes e parceiros da FaceTec.
- Não há alterações significativas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão 9.6.x para a versão 9.7.x são realizadas exatamente como as atualizações da versão 9.6.x.
- Consulte o Guia de Atualização da versão 9.7 para obter mais informações.
- Melhorias na taxa de sucesso e na compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualização/aprimoramento dos modelos oficiais de OCR.
- Melhorias na estabilidade e no gerenciamento de memória.
- Melhoria na precisão do OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo do lado do dispositivo e do servidor para mitigar ameaças de IA generativa.

_data: 21/05/2025_

- A versão 9.7 foi lançada! A versão 9.7 foi implementada em fases e agora está amplamente disponível para todos os clientes e parceiros da FaceTec.
- Não há mudanças drásticas, exceto certas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da versão v9.6.x para a versão v9.7.x são executadas exatamente como as atualizações da versão v9.6.x.
- Consulte o Guia de atualização da versão 9.7 para obter mais informações.
- Melhorias na taxa de sucesso e compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualizar/melhorar modelos oficiais de OCR.
- Melhorias na estabilidade e no gerenciamento de memória.
- Melhore a precisão do OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo do lado do dispositivo e do servidor para mitigar ameaças de IA generativa.

_data: 13/05/2025_

- A v9.7 foi lançada! A v9.7 foi implementada em fases e agora está amplamente disponível para todos os Clientes e Parceiros da FaceTec.
- Não há alterações significativas, exceto algumas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da v9.6.x para a v9.7.x são realizadas exatamente como as atualizações da v9.6.x.
- Melhorias na Taxa de Sucesso e na Compatibilidade de Dispositivos.
- Melhorias de Desempenho/Velocidade.
- Melhorias na Precisão do OCR.
- Atualização/Aprimoramento dos Modelos Oficiais de OCR.
- Melhorias na Estabilidade e no Gerenciamento de Memória.
- Aprimoramento da Precisão do OCR para a maioria dos Tipos de Documentos.
- Melhorias nas Verificações de Injeção de Vídeo do Dispositivo e do Servidor para mitigar Ameaças de IA Generativa.

### [Liveness 3D Iproov](https://github.com/oititec/liveness-js-example/blob/main/liveness-iproov/README.md)

_data: 10/04/2025_

- Implementação do Liveness 3D da Iproov no projeto
- Novo fluxo de autenticação com reconhecimento facial
- Consulte a documentação completa da implementação do Liveness 3D no link acima
- [Consulte também a documentação da Iproov](https://github.com/iProov/web)

### [FaceTec SDK: 9.7.50](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.7.50)

_data: 19/02/2025_

- Não há mudanças drásticas, exceto certas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- Consulte o Guia de atualização da versão 9.7 para obter mais informações.
- Melhorias na taxa de sucesso e na compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualizar/melhorar modelos oficiais de OCR.
- Melhorias na estabilidade e no gerenciamento de memória.
- Melhore a precisão do OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo do lado do dispositivo e do servidor para mitigar ameaças de IA generativa.

### [FaceTec SDK: 9.7.45](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.7.45)

_data: 10/01/2025_

- Não há mudanças drásticas, exceto certas pequenas remoções de APIs obsoletas em diversas APIs secundárias.
- As atualizações da v9.6.x para a v9.7.x são executadas exatamente como as atualizações da v9.6.x.
- Consulte o Guia de atualização da versão 9.7 para obter mais informações.
- Melhorias na taxa de sucesso e na compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Melhorias na precisão do OCR.
- Atualizar/melhorar modelos oficiais de OCR.
- Melhorias na estabilidade e no gerenciamento de memória.
- Melhore a precisão do OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo do lado do dispositivo e do servidor para mitigar ameaças de IA generativa.

### [FaceTec SDK: 9.7.40](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.7.40)

_data: 09/12/2024_

- Melhorias na taxa de sucesso e compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Aumento da precisão de OCR.
- Atualização/melhoria dos modelos oficiais de OCR.
- Melhorias de estabilidade e gerenciamento de memória.
- Melhorias na precisão de OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças de IA generativa.

### [FaceTec SDK: 9.7.33](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.7.33)

_data: 23/10/2024_

- Melhorias na taxa de sucesso e compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Aumento da precisão de OCR.
- Atualização/melhoria dos modelos oficiais de OCR.
- Melhorias de estabilidade e gerenciamento de memória.
- Melhorias na precisão de OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças de IA generativa.

### [FaceTec SDK: 9.7.28](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.7.28)

_data: 20/09/2024_

- Melhorias na taxa de sucesso e compatibilidade de dispositivos.
- Melhorias de desempenho/velocidade.
- Aumento da precisão de OCR.
- Atualização/melhoria dos modelos oficiais de OCR.
- Melhorias de estabilidade e gerenciamento de memória.
- Melhorias na precisão de OCR para a maioria dos tipos de documentos.
- Melhorias nas verificações de injeção de vídeo no dispositivo e no servidor para mitigar ameaças de IA generativa.

### [FaceTec SDK: 9.6.86](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.86)

_data: 10/06/2024_

- Atualização do feedback genérico.
- Implementadas diversas melhorias na interface do usuário (UI/UX).
- Aprimoramentos no registro de erros.
- Correções variadas de compatibilidade, estabilidade e desempenho.
- Pequenas melhorias nos modos de baixa luminosidade e escurecimento automático.
- Novas verificações de injeção de vídeo foram implementadas e aprimoradas, tanto no dispositivo quanto no servidor, para mitigar ameaças de IA generativa.
- Melhorias de desempenho em dispositivos de baixo e médio porte, resultando em uma maior taxa de sucesso.
- Melhorias na taxa de sucesso e compatibilidade de dispositivos.

### [FaceTec SDK: 9.6.82](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.82)

_data: 14/05/2024_

- Generic Feedback Updated.
- Numerous UI/UX Polish Fixes.
- Improved Logging in Error Cases.
- Numerous Compatibility, Stability, and Performance Fixes.
- Minor improvements to Low Light and Auto-Dimming Modes.
- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.

### [FaceTec SDK: 9.6.75](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.75)

_data: 26/03/2024_

- Generic Feedback Updated.
- Numerous UI/UX Polish Fixes.
- Improved Logging in Error Cases.
- Numerous Compatibility, Stability, and Performance Fixes.
- Minor improvements to Low Light and Auto-Dimming Modes.
- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.

### [FaceTec SDK: 9.6.66](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.66)

_data: 25/01/2024_

- Generic Feedback Updated.
- Numerous UI/UX Polish Fixes.
- Improved Logging in Error Cases.
- Numerous Compatibility, Stability, and Performance Fixes.
- Minor improvements to Low Light and Auto-Dimming Modes.
- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.

### [FaceTec SDK: 9.6.58](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.58)

_data: 28/11/2023_

- Generic Feedback Updated.
- Numerous UI/UX Polish Fixes.
- Improved Logging in Error Cases.
- Numerous Compatibility, Stability, and Performance Fixes.
- Minor improvements to Low Light and Auto-Dimming Modes.
- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.

### [FaceTec SDK: 9.6.53](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.53)

_data: 24/10/2023_

- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.
- Fixes for multiple issues affecting usability when integrated into a iFrame-based Applications.
- Various stability improvement fixes.
- Improvements to Blind User Assistance Mode.
- ID Scanning - The size in MB of the Back IDScan has been greatly reduced (50% or more in many cases).

### [FaceTec SDK: 9.6.48](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.48)

_data: 19/09/2023_

- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.
- Fixes for multiple issues affecting usability when integrated into a iFrame-based Applications.
- Various stability improvement fixes.
- Improvements to Blind User Assistance Mode.
- ID Scanning - The size in MB of the Back IDScan has been greatly reduced (50% or more in many cases).

### [FaceTec SDK: 9.6.47](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.47)

_data: 14/09/2023_

- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.
- Fixes for multiple issues affecting usability when integrated into a iFrame-based Applications.
- Various stability improvement fixes.
- Improvements to Blind User Assistance Mode.
- ID Scanning - The size in MB of the Back IDScan has been greatly reduced (50% or more in many cases).

### [FaceTec SDK: 9.6.42](https://github.com/oititec/liveness-js-example/blob/main/assets/js/9.6.42)

_data: 10/08/2023_

- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.
- Fixes for multiple issues affecting usability when integrated into a iFrame-based Applications.
- Various stability improvement fixes.
- Improvements to Blind User Assistance Mode.
- ID Scanning - The size in MB of the Back IDScan has been greatly reduced (50% or more in many cases).

### FaceTec SDK: 9.6.34

_data: 14/06/2023_

- Added New Device-side and Server-side Video Injection Checks to mitigate Generative AI Threats.
- Performance improvements on low-tier and mid-tier devices leading to Success Rate Improvements.
- Fixes for multiple issues affecting usability when integrated into a iFrame-based Applications.
- Various stability improvement fixes.
- Improvements to Blind User Assistance Mode.

### FaceTec SDK: 9.6.30

_data: 16/05/2023_

### FaceTec SDK: 9.6.26

_data: 17/04/2023_

### FaceTec SDK: 9.6.24

_data: 31/03/2023_

### FaceTec SDK: 9.6.21

_data: 09/03/2023_

- Added significant new Device and Server SDK AI layers to protect against sophisticated Level 5 Attacks.
- Numerous Compatibility, Stability, and Performance Improvements.
- Update I'm Ready Screen timer that auto-sends Users into the Face Scan UI in Blind User Assist Mode to 30 seconds to give visually impaired Users more time to prepare for the Face Scan.
