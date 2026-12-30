# Disposition de clavier Bépo Dev

Fichier xkb et keylayout de la disposition Bépo modifié pour « optimiser » mon usage du Bépo dans le cadre de mon activité le développement.

![Disposition BépoDev](bepoDev-simplifiee.png)

## Modifications apportées

- Passage en accès direct des touches < >.
- ~Déplacement de … pour ne pas les perdres suite au remapping.~ (Suppression dans la version 1.1, réalignement avec le Bépo)
- Remplacement de la touche Verr Maj. par Altgr.
- Déplacement des symboles plus lié au développement ({}, (), []) en accès sur la main droite sur le layer Altgr.
- Inversion du W et du Ç.
- ~Ajout d'un pavé numérique sous la main gauche avec Maj + Altgr (main droite)~ (Suppression dans la version 1.1)
- ~Ajout du point médian (·) sur Altgr + .~ (Suppression sur la version 1.1, réalignement avec le Bépo)

## Utilisation

### Wayland

#### Hyprland

L'installation dans Hyprland se réalise de la façon suivante :

```sh
cd /usr/share/X11/xkb/symbols
sudo wget https://raw.githubusercontent.com/c4software/bepo_developpeur/master/linux/bepoDev
sudo cp bepoDev custom
```

Puis dans la configuration de Hyprland (`hyprland.conf`) :

```yml
# …
input {
    kb_layout = bepoDev
    kb_options = ralt:caps # Permet de remapper la touche Verr Maj. en Altgr.
}
# …
```

#### Gnome (Non root)

```sh
mkdir -p ~/.config/xkb/symbols
mkdir -p ~/.config/xkb/rules

cd ~/.config/xkb/symbols
wget https://raw.githubusercontent.com/c4software/bepo_developpeur/master/linux/bepoDev

cd ~/.config/xkb/rules
wget https://raw.githubusercontent.com/c4software/bepo_developpeur/master/linux/evdev.lst
wget https://raw.githubusercontent.com/c4software/bepo_developpeur/master/linux/evdev.xml

cd ~/.config/xkb/rules
ln -s evdev.lst base.lst
ln -s evdev.xml base.xml

echo "Pour finaliser l'installation, déconnectez-vous puis reconnectez-vous."
```

Source: [https://github.com/qwerty-fr/qwerty-fr/issues/49#issuecomment-1405254634]

### X11

#### Installation root

### Manuellement

```sh
cd /usr/share/X11/xkb/symbols
sudo wget https://raw.githubusercontent.com/c4software/bepo_developpeur/master/linux/bepoDev
setxkbmap -v bepoDev
```

Pour que la disposition soit disponible dans Gnome (et dans les différents DE). Ajouter dans le fichier `/usr/share/X11/xkb/rules/evdev.xml`

```sudo gedit /usr/share/X11/xkb/rules/evdev.xml```

```xml
<layout>
    <configItem>
        <name>bepoDev</name>
        <shortDescription>bp</shortDescription>
        <description>BepoDev</description>
        <languageList>
            <iso639Id>fra</iso639Id>
        </languageList>
    </configItem>
    <variantList>
    </variantList>
</layout>
```

! Attention une modification incorrecte dans ce fichier entrainera un plantage de Gnome-Shell !

#### Installation non root

```sh
mkdir -p ~/.xkb/symbols/
cd ~/.xkb/symbols/
wget https://github.com/c4software/gnome-shell-xkbswitcher/archive/master.zip
```

### X11, utilisation sans droit root

- Créer le chemin ~/.xkb/symbols/
- Déplacer le fichier bepoDev dans ~/.xkb/symbols/
- Appliquer la modification :

```sh
setxkbmap -I ~/.xkb bepoDev -print | xkbcomp -I$HOME/.xkb - $DISPLAY
```

Ou via l'extension Gnome : [https://github.com/c4software/xkbswitcher](https://github.com/c4software/xkbswitcher)

### OSX

L'installation se fait dans le dossier global `/Library/Keyboard Layouts/` : la disposition est alors disponible pour tous les utilisateurs de la machine.

⚠️ Attention Safari à l'air de corrompre le fichier .keylayout « le plus simple » c'est de récupérer le fichier avec curl (présent de base sur macOS) :

```sh
sudo curl -fL -o "/Library/Keyboard Layouts/bepoDev11.keylayout" https://raw.githubusercontent.com/c4software/bepo_developpeur/master/osx/bepoDev11.keylayout
sudo chown root:wheel "/Library/Keyboard Layouts/bepoDev11.keylayout"
sudo chmod 644 "/Library/Keyboard Layouts/bepoDev11.keylayout"
```

Redémarrer, puis ajouter « BepoDev 1.1 » dans Réglages Système > Clavier > Méthodes de saisie.

⚠️ Écran de login : la disposition n'y est pas garantie. Pour tenter de l'avoir, activer l'affichage du menu de saisie dans la fenêtre d'ouverture de session. Sur les versions récentes de macOS, des utilisateurs signalent que les dispositions tierces n'y apparaissent pas, ou plus après un redémarrage. Garder une disposition Apple activée (et un mot de passe que l'on sait taper avec) pour ne pas se retrouver bloqué, en particulier avec FileVault.
