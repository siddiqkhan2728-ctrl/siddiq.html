# siddiq.html
index.html
<?php
session_start();
include '../db.php';

if (!isset($_SESSION['admin_id'])) {
    header("Location: admin_login.php");
    exit();
}

// Get statistics
$total_products = mysqli_fetch_assoc(mysqli_query($conn, "SELECT COUNT(*) as count FROM products"))['count'];
$total_orders = mysqli_fetch_assoc(mysqli_query($conn, "SELECT COUNT(*) as count FROM orders"))['count'];
$total_users = mysqli_fetch_assoc(mysqli_query($conn, "SELECT COUNT(*) as count FROM users"))['count'];
$total_revenue = mysqli_fetch_assoc(mysqli_query($conn, "SELECT SUM(total_amount) as sum FROM orders"))['sum'];
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Admin Dashboard - MeKup</title>
    <link rel="stylesheet" href="../style.css">
    <style>
        body { background: #f5f7fa; }
        .admin-wrapper { display: flex; min-height: 100vh; }
        
        .sidebar {
            width: 250px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 20px;
            position: fixed;
            height: 100%;
        }
        
        .sidebar h2 { text-align: center; margin-bottom: 40px; }
        .sidebar a {
            display: block;
            padding: 15px 20px;
            color: white;
            margin-bottom: 10px;
            border-radius: 10px;
            transition: 0.3s;
        }
        .sidebar a:hover, .sidebar a.active {
            background: rgba(255,255,255,0.2);
        }
        
        .main-content {
            margin-left: 250px;
            padding: 30px;
            width: calc(100% - 250px);
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }
        
        .stat-card {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .stat-card h3 { color: #666; font-size: 14px; margin-bottom: 10px; }
        .stat-card .number { font-size: 36px; font-weight: bold; color: #667eea; }
        .stat-card .icon { font-size: 40px; float: right; }
        
        .recent-orders {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .recent-orders h3 { margin-bottom: 20px; color: #333; }
        
        table { width: 100%; border-collapse: collapse; }
        th, td { padding: 15px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #667eea; color: white; }
    </style>
</head>
<body>
    <div class="admin-wrapper">
        <div class="sidebar">
            <h2>💄 MeKup Admin</h2>
            <a href="dashboard.php" class="active">📊 Dashboard</a>
            <a href="products.php">🧴 Products</a>
            <a href="orders.php">📦 Orders</a>
            <a href="users.php">👥 Users</a>
            <a href="logout.php">🚪 Logout</a>
        </div>
        
        <div class="main-content">
            <h1 style="margin-bottom: 30px;">📊 Dashboard Overview</h1>
            
            <div class="stats-grid">
                <div class="stat-card">
                    <h3>Total Products</h3>
                    <span class="number"><?php echo $total_products; ?></span>
                    <span class="icon">🧴</span>
                </div>
                <div class="stat-card">
                    <h3>Total Orders</h3>
                    <span class="number"><?php echo $total_orders; ?></span>
                    <span class="icon">📦</span>
                </div>
                <div class="stat-card">
                    <h3>Total Users</h3>
                    <span class="number"><?php echo $total_users; ?></span>
                    <span class="icon">👥</span>
                </div>
                <div class="stat-card">
                    <h3>Total Revenue</h3>
                    <span class="number">₹<?php echo number_format($total_revenue ?: 0, 0); ?></span>
                    <span class="icon">💰</span>
                </div>
            </div>
            
            <div class="recent-orders">
                <h3>📦 Recent Orders</h3>
                <table>
                    <thead>
                        <tr>
                            <th>Order ID</th>
                            <th>User</th>
                            <th>Amount</th>
                            <th>Status</th>
                            <th>Date</th>
                        </tr>
                    </thead>
                    <tbody>
                        <?php
                        $recent_orders = mysqli_query($conn, "SELECT orders.*, users.name as user_name FROM orders JOIN users ON orders.user_id = users.id ORDER BY orders.id DESC LIMIT 5");
                        while($order = mysqli_fetch_assoc($recent_orders)):
                        ?>
                        <tr>
                            <td>#<?php echo $order['id']; ?></td>
                            <td><?php echo $order['user_name']; ?></td>
                            <td>₹<?php echo number_format($order['total_amount'], 2); ?></td>
                            <td><span style="background: #e8f5e9; color: #2e7d32; padding: 5px 15px; border-radius: 15px;"><?php echo $order['status']; ?></span></td>
                            <td><?php echo date('d M Y', strtotime($order['created_at'])); ?></td>
                        </tr>
                        <?php endwhile; ?>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</body>
</html>
