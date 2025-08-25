The engine would work just fine using int instead of [[Color]], [[Square]] etc., but it is better to introduce some type-safety by defining own types and their operators. Because of that you will get a compiler error when attempting to use Color instead of Square or trying to add two Color variables together. In fact, there are only two things you can do with Color: flip it so that White becomes Black or another way round using the ~ operator, or use the ++ operator to traverse the loop and do something both with white and black pieces. Similarly, multiplying E2 by E4 makes no sense in chess. Publius defines operators for the following types:

* [[Color]]
* [[Square]]
* [[PieceType]]
* [[ColoredPiece]]