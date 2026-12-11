Exercice 1
Objectif pédagogique
Appliquer les principes d’encapsulation en Python : attributs protégés, privés, propriétés, validation des données, et séparation interface/interne.
Diagramme UML
+---------------------+
|      CompteBancaire |
+---------------------+
| - _titulaire        |
| - __solde           |
+---------------------+
| + deposer()         |
| + retirer()         |
| + solde (propriété) |
+---------------------+
Étapes d’implémentation
Créer une classe CompteBancaire avec deux attributs : _titulaire (protégé), __solde (privé).
Ajouter des méthodes deposer(montant) et retirer(montant) avec vérification de validité.
Utiliser @property pour exposer solde en lecture seule.
Empêcher toute modification directe du solde depuis l’extérieur.
Exemple de code
class CompteBancaire:
    def __init__(self, titulaire, solde_initial=0):
        self._titulaire = titulaire
        self.__solde = solde_initial

    def deposer(self, montant):
        if montant > 0:
            self.__solde += montant
        else:
            print("Montant invalide.")

    def retirer(self, montant):
        if 0 < montant <= self.__solde:
            self.__solde -= montant
        else:
            print("Fonds insuffisants ou montant invalide.")

    @property
    def solde(self):
        return self.__solde

    def __str__(self):
        return f"Titulaire : {self._titulaire}, Solde : {self.solde} €"
Utilisation
if __name__ == "__main__":
    compte = CompteBancaire("Ali", 1000)
    compte.deposer(200)
    compte.retirer(150)
    print(compte)
    print("Solde accessible (lecture) :", compte.solde)

    # Tentative de modification directe
    compte.solde = 500  # Ne fonctionnera pas
Résultat attendu
Titulaire : Ali, Solde : 1050 €
Solde accessible (lecture) : 1050
Traceback (most recent call last):
  ...
AttributeError: can't set attribute 'solde'
Extensions
Ajouter un historique des opérations dans une liste _operations.
Créer une classe dérivée CompteEpargne avec un taux d’intérêt annuel et une méthode calculer_interet().
Protéger l'accès aux données via __setattr__ si besoin.

Exercice 2
Objectif pédagogique
Mettre en œuvre l’association entre classes via la composition. Ce TP montre comment une classe peut utiliser une autre sans héritage, illustrant ainsi une relation de type « a un » ou « utilise ».
Diagramme UML
+------------------+           +------------------------+
|     Client       |<>-------->|     CompteBancaire     |
+------------------+           +------------------------+
| - nom: str       |           | - __solde: float       |
| - compte         |           +------------------------+
| + afficher()     |           | + deposer()            |
+------------------+           | + retirer()            |
                               | + get_solde()          |
                               +------------------------+
Étapes
Créer CompteBancaire avec les méthodes deposer, retirer, get_solde, avec encapsulation du solde.
Créer Client avec nom et une instance de CompteBancaire.
Implémenter afficher() dans Client pour afficher son nom et le solde de son compte.
Code
class CompteBancaire:
    def __init__(self, solde_initial=0.0):
        self.__solde = solde_initial

    def deposer(self, montant):
        if montant > 0:
            self.__solde += montant

    def retirer(self, montant):
        if 0 < montant <= self.__solde:
            self.__solde -= montant

    def get_solde(self):
        return self.__solde

class Client:
    def __init__(self, nom):
        self.nom = nom
        self.compte = CompteBancaire()

    def afficher(self):
        print(f"Client : {self.nom}, Solde : {self.compte.get_solde()}€")
Exemple d’utilisation
cli = Client("Yassir")
cli.compte.deposer(300)
cli.compte.retirer(50)
cli.afficher()
Résultat attendu
Client : Yassir, Solde : 250.0€
Extensions
Ajouter un identifiant unique pour chaque compte.
Lier plusieurs comptes à un même client via une liste.
Générer un relevé d’opérations avec horodatage.

