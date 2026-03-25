# Antonyclass User {
    int id;
    String name;

    User(int id, String name) {
        this.id = id;
        this.name = name;
    }
}

// Repository class
import java.util.ArrayList;
import java.util.List;

class UserRepository {
    private List<User> users = new ArrayList<>();

    // Add user
    public void addUser(User user) {
        users.add(user);
    }

    // Get all users
    public List<User> getUsers() {
        return users;
    }

    // Find user by ID
    public User getUserById(int id) {
        for (User user : users) {
            if (user.id == id) {
                return user;
            }
        }
        return null;
    }
}

// Main class to test
public class Main {
    public static void main(String[] args) {
        UserRepository repo = new UserRepository();

        repo.addUser(new User(1, "John"));
        repo.addUser(new User(2, "Antony"));

        for (User user : repo.getUsers()) {
            System.out.println(user.name);
        }
    }
}
