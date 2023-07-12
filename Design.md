## Classes
```mermaid
classDiagram
class Card {
-str suit
-str str_nbr
-int nbr
}
class Deck {
-Card[] card
+init()
+shuffle()
}
class ExtraRules {
-str rule_name
}
class Player {
-str name
-Card[] hand
}
class Daifugo {
-str name

}
class RuleApplier {
-int[] card_rank [14, 12, 13, 1, 2, 3, 4, ..., 11]
- ExtraRules rules
+revolutionize()
}

Card <-- Deck
Card <-- Player
Deck <-- Daifugo
Player <-- Daifugo
ExtraRules <-- RuleApplier
RuleApplier <-- Daifugo
```