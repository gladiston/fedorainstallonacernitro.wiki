Os mais experientes em geral colocam a partição /home separada e ao reinstalar o sistema deixam essa partição sem formatação e daí reaproveitam o que já tinham nela. Essa abordagem é muito boa, contudo há um pequeno problema, porém fácil de resolver: configurações anteriores de temáticas.
As configurações de quem logou-se antes poderiam ter fontes, temas e papéis de parede que antes existiam, mas agora que instalou o sistema não existem mais, essa configuração fica orfão dos arquivos e programas que antes existiam. Por exemplo, talvez a fonte de terminal tenha sido xxxxxxx e agora que o sistema foi reinstalado a fonte xxxxxxx ainda não está instalada e como resultado ao abrir o terminal surge uma fonte esquisita que não é a default do sistema e tampouco a xxxxxxxx. Para lidar com este problema, antes de formatar o sistema eu costume saber qual era a aparência original anterior com os comandos:
`gsettings get org.gnome.desktop.interface document-font-name 'Sans 11'`
`gsettings get org.gnome.desktop.interface font-name'Ubuntu 11'`
`gsettings get org.gnome.desktop.interface monospace-font-name 'Ubuntu Mono 13'`
`gsettings get org.gnome.desktop.background picture-uri 'file:///usr/share/backgrounds/warty-final-ubuntu.png'`
`gsettings get org.gnome.shell.extensions.user-theme name `

Daí após o primeiro login no sistema poderemos restaurar o original que vem com o sistema e assim resolvemos possíveis configurações órfãs:
`gsettings set org.gnome.desktop.interface document-font-name 'Sans 11'`
`gsettings set org.gnome.desktop.interface font-name 'Ubuntu 11'`
`gsettings set org.gnome.desktop.interface monospace-font-name 'Ubuntu Mono 13'`
`gsettings set org.gnome.desktop.background picture-uri 'file:///usr/share/backgrounds/warty-final-ubuntu.png'`
`gsettings set org.gnome.shell.extensions.user-theme name "Flat-Remix"`

***

e depois que as temáticas anteriormente foram instaladas, repetimos o comando acima com os nomes que salvamos antes.

Se seu login depois de instalado será gladiston e já havia um /home/gladiston antes, então renomeie para /home/gladiston.1 porque o Ubuntu remove a pasta anterior ao invés de aproveitá-la. Isso foi uma constatação que percebi ser muito ruim. A distro Manjaro por exemplo,simplesmente renomeia a /home antiga para @home e você nunca perde nada.

