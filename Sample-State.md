# Sample State


entities: {
    users: {
        2: {
            id: 2,
            username: "Mei Huang",
            email: "mei.huang15@gmail.com",
        },
        8: {
            id: 8,
            username: "Tyler Chau",
            email: "tylerchau88@gmail.com",
        },
        15: {
            id: 15,
            username: "Bonnie Fan",
            email: "cowbee@yahoo.com",
        },
    },
    categories: {
        1: {
            id: 1,
            category: 'Electronics',
        },
        2: {
            id: 2,
            category: 'Beauty & Health',
        },
        3: {
            id: 3,
            category: 'Food and Groceries',
        }
    },
    products: {
        1: {
            id: 1,
            productName: "Nintendo Switch - OLED Model with White Joy-con",
            description: "Introducing the newest member of the Nintendo Switch family. Play at home on the TV or on-the-go with a vibrant 7-inch OLED screen with the Nintendo Switch – OLED Model system.",
            productImage: "http://example.com/switch.jpg"
            inventory: 150, 
            price: 349.00,
            sellerId: 8
            categoryId: 1,
            
        },
        2: {
            id: 2,
            productName: "Grapes",
            description: "A cluster of small round fruits",
            productImage: "http://example.com/grapes.jpg"
            inventory: 15, 
            price: 9.00,
            sellerId: 15
            categoryId: 3,
        },
        3: {
            id: 3,
            productName: "Sunscreen",
            description: "Protection from the sun for the face",
            productImage: "http://example.com/sunscreen.jpg"
            inventory: 1500, 
            price: 20.00,
            sellerId: 2
            categoryId: 2,
        },
    },
    cart: {
        1: {
            id: 1,
            userId: 2,
        },
        2: {
            id: 2,
            userId: 8,
        },
        3: {
            id: 3,
            userId: 15,
        },
    },
    cartItems: {
        1: {
            id: 1
            cartId: 1,
            productId: 1,
            quantity: 2,
        },
        2: {
            id: 2
            cartId: 2,
            productId: 2,
            quantity: 5,
        },
        3: {
            id: 3
            cartId: 3,
            productId: 3,
            quantity: 20,
        },
    },
    reviews: {
        1: {
            id: 1,
            productId: 1,
            userId: 2,
            rating: 4,
            comment: "I love this switch!",
        },
        2: {
            id: 2,
            productId: 2,
            userId: 8,
            rating: 2,
            comment: "These grapes could be better",
        },
        3: {
            id: 3,
            productId: 3,
            userId: 15,
            rating: 3,
            comment: "This sunscreen is okay",
        },
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect credentials"],
        productForm: ["Please enter a valid product"],
        reviewForm: ["Please enter a valid review"],
        signup: ["Please try again, invalid username/password"]
    },
    session: { 
        currentUser: 2
    }
}
