### Test de non-regression

**Contexte**

**Scenario 1**
- userA - homeserver1: liste rouge
- userB - homeserver1: pas sur liste rouge
- userC - homeserver2: pas sur liste rouge
- userD - homeserver2: pas sur liste rouge

Resultat:
- userA n'est visible par userB
- userA n'est visible par userC

**Scenario 2**
- userA - homeserver1: liste rouge
- userB - homeserver1: pas sur liste rouge
- userC - homeserver2: pas sur liste rouge
- userD - homeserver2: pas sur liste rouge
- userA est dans un salon public sur homeserver1

Resultat:
- userA n'est visible par userB
- userA n'est visible par userC

**Scenario 3**
- userA - homeserver1: liste rouge
- userB - homeserver1: pas sur liste rouge
- userC - homeserver2: pas sur liste rouge
- userD - homeserver2: pas sur liste rouge
- userA est dans un salon public TTT sur homeserver1
- userD est dans un salon public TTT sur homeserver1

Resultat:
- userA n'est visible par userB
- userA est visible par userC
