# Affichage des états de vérification pour tous vos commits

Vous pouvez activer le mode vigilant pour que la vérification des signatures de commit marque tous vos commits et toutes vos balises avec un état de vérification de signature.

## À propos du mode vigilant

Quand vous travaillez localement sur votre ordinateur, Git vous permet de définir l’auteur de vos modifications et l’identité du commiteur. Aussi, pour les autres utilisateurs, il peut être plus difficile de s’assurer que c’est bien vous qui avez créé les commits et les étiquettes. Pour résoudre ce problème, vous pouvez signer vos commits et étiquettes. Pour plus d’informations, consultez « [Signature de commits](/fr/authentication/managing-commit-signature-verification/signing-commits) » et « [Signature d’étiquettes](/fr/authentication/managing-commit-signature-verification/signing-tags) ». GitHub marque les commits et tags signés avec un statut de vérification.

Par défaut, les commits et les étiquettes sont marqués comme « Vérifiés » s’ils sont signés avec une clé GPG, SSH ou S/MIME qui a été vérifiée. Si un commit ou une étiquette a une signature qui ne peut pas être vérifiée par GitHub, le commit ou l’étiquette est marqué comme « Non vérifié ». Dans tous les autres cas, aucun état de vérification n’est affiché.

Toutefois, vous pouvez renforcer la confiance des autres utilisateurs à l’égard de l’identité attribuée à vos commits et étiquettes en activant le mode vigilant dans vos paramètres GitHub. Quand le mode vigilant est activé, tous vos commits et étiquettes sont marqués avec l’un des trois états de vérification :

| Statut | Description |
| ------ | ----------- |
| **Vérifié** | La validation est signée, la signature a été vérifiée avec succès et le validateur est le seul auteur qui a activé le mode vigilant. |
| **Partiellement vérifié** | La validation est signée et la signature a été vérifiée avec succès, mais l’auteur de la validation : a) n’est pas le validateur et b) a activé le mode vigilant. Dans ce cas, la signature de validation ne garantit pas le consentement de l’auteur. La validation n’est donc que partiellement vérifiée. |
| **Non vérifié** | L’une des affirmations suivantes est vraie :<br>- La validation est signée, mais la signature n’a pas pu être vérifiée.<br>- La validation n’est pas signée et le validateur a activé le mode vigilant.<br>- La validation n’est pas signée et un auteur a activé le mode vigilant. |

Vous devez activer le mode vigilant uniquement si vous signez tous vos commits et étiquettes et utilisez une adresse e-mail vérifiée pour votre compte GitHub comme adresse e-mail de commiteur. Quand ce mode est activé, les commits ou étiquettes non signés que vous générez localement et poussez (push) sur GitHub sont marqués comme « Non vérifiés ».

Vous pouvez vérifier l’état de vérification de vos commits ou tags signés sur GitHub et voir pourquoi vos signatures de commit ne sont pas vérifiées. Pour plus d’informations, consultez « [Contrôle de l’état de la vérification de la signature du commit et de l’étiquette](/fr/authentication/troubleshooting-commit-signature-verification/checking-your-commit-and-tag-signature-verification-status) ».

## Activation du mode vigilant

1. Dans le coin supérieur droit de n’importe quelle page sur GitHub, cliquez sur votre photo de profil, puis sur **Paramètres**.
2. Dans la section « Accès » de la barre latérale, cliquez sur **Clés SSH et GPG**.
3. Sous « Mode vigilant », sélectionnez **Marquer les commits non signés comme non vérifiés**.