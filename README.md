# task-3
<?php
require 'db.php';
session_start();

// Redirect to login if the user is not authenticated
if (!isset($_SESSION['user_id'])) {
    header('Location: login.php');
    exit;
}

// Check if a post ID is provided in the URL
if (!isset($_GET['id'])) {
    die("No post ID specified.");
}

$post_id = $_GET['id'];
$user_id = $_SESSION['user_id'];
$role = $_SESSION['role'];
$post = null;

try {
    // Fetch the post to check ownership
    $sql_check = "SELECT user_id, title, content FROM posts WHERE id = ?";
    $stmt_check = $pdo->prepare($sql_check);
    $stmt_check->bindParam(1, $post_id, PDO::PARAM_INT);
    $stmt_check->execute();
    $post = $stmt_check->fetch(PDO::FETCH_ASSOC);

    // If the post doesn't exist or the user is not the owner and not an admin, deny access
    if (!$post || ($post['user_id'] != $user_id && $role != 'admin')) {
        die("Permission denied. You can only edit your own posts.");
    }
} catch (PDOException $e) {
    die("Error: " . htmlspecialchars($e->getMessage()));
}


if ($_SERVER['REQUEST_METHOD'] == 'POST') {
    $title = trim($_POST['title']);
    $content = trim($_POST['content']);

    if (empty($title) || empty($content)) {
        die("Title and content cannot be empty.");
    }

    try {
        // Update the post in the database
        $sql_update = "UPDATE posts SET title = ?, content = ? WHERE id = ?";
        $stmt_update = $pdo->prepare($sql_update);
        $stmt_update->bindParam(1, $title, PDO::PARAM_STR);
        $stmt_update->bindParam(2, $content, PDO::PARAM_STR);
        $stmt_update->bindParam(3, $post_id, PDO::PARAM_INT);
        $stmt_update->execute();

        header('Location: index.php');
        exit;
    } catch (PDOException $e) {
        die("Error updating post: " . htmlspecialchars($e->getMessage()));
    }
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edit Post</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f4f4f4; color: #333; margin: 0; padding: 0; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
        .container { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1); width: 100%; max-width: 600px; }
        h1 { text-align: center; color: #555; margin-bottom: 20px; }
        .form-group { margin-bottom: 15px; }
        label { display: block; margin-bottom: 5px; font-weight: bold; }
        input[type="text"], textarea { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
        textarea { resize: vertical; min-height: 150px; }
        button { width: 100%; padding: 12px; background-color: #007bff; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; }
        button:hover { background-color: #0056b3; }
        .back-link { text-align: center; margin-top: 15px; }
        .back-link a { color: #5cb85c; text-decoration: none; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Edit Post</h1>
        <form action="edit_post.php?id=<?php echo htmlspecialchars($post_id); ?>" method="post">
            <div class="form-group">
                <label for="title">Title</label>
                <input type="text" id="title" name="title" value="<?php echo htmlspecialchars($post['title']); ?>" required>
            </div>
            <div class="form-group">
                <label for="content">Content</label>
                <textarea id="content" name="content" required><?php echo htmlspecialchars($post['content']); ?></textarea>
            </div>
            <button type="submit">Update Post</button>
        </form>
        <div class="back-link">
            <a href="index.php">Cancel and Go Back</a>
        </div>
    </div>
</body>
</html>
