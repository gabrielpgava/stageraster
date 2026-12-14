# Licenciamento e distribuição

Status: objetivo open source confirmado; licença específica ainda não aprovada. Repositório público não equivale a licença open source. Não inserir texto legal ou declarar licença escolhida em nome do mantenedor. Resolver antes de aceitar contribuições de terceiros ou publicar release; idealmente antes do primeiro código distribuível.

## Decisão sugerida ao mantenedor

| Opção OSI | Consequência resumida |
|---|---|
| Apache-2.0 | Permissiva, inclui concessão expressa de patentes de contribuidores nos termos da licença; recomendação se objetivo for adoção ampla e uso comercial |
| MPL-2.0 | Copyleft por arquivo, modificações em arquivos cobertos permanecem abertas quando distribuídas; pode conviver com módulos distintos sob outras licenças conforme termos |
| GPL-3.0 | Copyleft mais amplo para obras derivadas distribuídas; pode complicar integração com SDKs proprietários, requer análise específica |

MIT também é permissiva. PolyForm Shield é source-available com restrições, não é licença aprovada pela OSI. Não aplicar automaticamente a política de outros projetos. Referências https://opensource.org/licenses ; https://www.apache.org/licenses/LICENSE-2.0 ; https://www.mozilla.org/MPL/2.0/ ; https://www.gnu.org/licenses/gpl-3.0.html . Revisão jurídica quando necessário, inclusive titularidade do software pela Ideal Opposite, créditos de contribuições e marcas.

## Dependências e codecs

- Rust, windows-rs, egui, GStreamer e plugins: verificar licenças SPDX de versões efetivas e dependências transitivas; GStreamer tem componentes LGPL e plugins com condições diferentes, consultar https://gstreamer.freedesktop.org/documentation/frequently-asked-questions/licensing.html e https://gstreamer.freedesktop.org/ . Não presumir que todos os plugins ou builds redistribuídos têm a mesma licença.
- H.264/H.265 e demais codecs podem envolver patentes e obrigações conforme distribuição, implementação e jurisdição. Usar decodificador do SO/GPU quando tecnicamente indicado não elimina automaticamente todas as obrigações. Avaliar pacote final, não fornecer aconselhamento jurídico definitivo.
- NDI SDK: dependência opcional, separada por feature/adapter; núcleo compila sem SDK/runtime. Ver termos atuais e requisitos de atribuição/links em https://docs.ndi.video/all/developing-with-ndi/sdk/licensing . Não commitar arquivos do SDK/DLL nem redistribuir sem conferir EULA, versão, exclusões, branding e compatibilidade com a licença escolhida. Preferir descoberta do runtime instalado/licenciado pelo usuário quando permitido. Se ausente, mostrar indisponível sem impedir uso do restante.
- Spout2: repositório upstream declara BSD-2-Clause, validar a versão e notices antes de integrar: https://github.com/leadedge/Spout2 . Adaptador C++/FFI pequeno se necessário. Mesmo cuidado para SDKs de captura e drivers.
- Assets: somente próprios, sintéticos ou com licença compatível. Sem material do Resolume, vídeos de clientes, logos de terceiros no produto sem direitos.

Antes de release: inventário/SBOM, lockfile, avisos de licença e copyright, matriz de SDKs opcionais, instruções de instalação, avaliação de distribuição (incluindo instalador, DLLs, plugins e codecs), teste em máquina limpa. Se incompatibilidade jurídica não for resolvida, desabilitar/retirar o módulo do pacote, não alterar silenciosamente a licença do núcleo. Sem marca, afiliação ou compatibilidade oficial alegada com fabricantes.
