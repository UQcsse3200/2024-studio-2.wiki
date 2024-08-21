Carrot is a subclass of the Food class. This item provides values for the quantity, limit, texture, name and item code for this specific item.


 public Carrot(Texture foodTexture) {
        super("Carrot", 6, 10, 5, new FeedEffect(3));
        this.carrotTexture = new Texture("foodTexture/carrot.png");
    }
