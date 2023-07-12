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
-str role
-Card[] hand
+input()
}
class Daifugo {
-int id
-int round
+round_init()
+round_update()
+round_destroy()
+distribute_cards()
+unfair_trade()
+assign_role()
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