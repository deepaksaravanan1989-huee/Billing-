import React, { useState } from 'react';
import { Plus, Trash2, Receipt, UtensilsCrossed } from 'lucide-react';

const TamilNaduRestaurantBilling = () => {
  const [orders, setOrders] = useState([]);
  const [customerName, setCustomerName] = useState('');
  const [tableNumber, setTableNumber] = useState('');
  const [selectedCategory, setSelectedCategory] = useState('all');

  const menuItems = [
    { id: 1, name: 'Idli (2 pcs)', price: 40, category: 'tiffin' },
    { id: 2, name: 'Dosa', price: 50, category: 'tiffin' },
    { id: 3, name: 'Masala Dosa', price: 70, category: 'tiffin' },
    { id: 4, name: 'Pongal', price: 60, category: 'tiffin' },
    { id: 5, name: 'Vada (2 pcs)', price: 35, category: 'tiffin' },
    { id: 6, name: 'Uttapam', price: 65, category: 'tiffin' },
    { id: 7, name: 'Meals', price: 150, category: 'meals' },
    { id: 8, name: 'Special Meals', price: 200, category: 'meals' },
    { id: 9, name: 'Mini Meals', price: 120, category: 'meals' },
    { id: 10, name: 'Sambar Rice', price: 90, category: 'rice' },
    { id: 11, name: 'Curd Rice', price: 80, category: 'rice' },
    { id: 12, name: 'Lemon Rice', price: 85, category: 'rice' },
    { id: 13, name: 'Tamarind Rice', price: 85, category: 'rice' },
    { id: 14, name: 'Chicken Biryani', price: 180, category: 'biryani' },
    { id: 15, name: 'Mutton Biryani', price: 220, category: 'biryani' },
    { id: 16, name: 'Veg Biryani', price: 140, category: 'biryani' },
    { id: 17, name: 'Chicken 65', price: 200, category: 'starters' },
    { id: 18, name: 'Gobi 65', price: 150, category: 'starters' },
    { id: 19, name: 'Paneer Tikka', price: 180, category: 'starters' },
    { id: 20, name: 'Filter Coffee', price: 30, category: 'beverages' },
    { id: 21, name: 'Tea', price: 20, category: 'beverages' },
    { id: 22, name: 'Buttermilk', price: 25, category: 'beverages' },
    { id: 23, name: 'Payasam', price: 50, category: 'desserts' },
    { id: 24, name: 'Kesari', price: 45, category: 'desserts' }
  ];

  const categories = [
    { id: 'all', name: 'All Items' },
    { id: 'tiffin', name: 'Tiffin' },
    { id: 'meals', name: 'Meals' },
    { id: 'rice', name: 'Rice Varieties' },
    { id: 'biryani', name: 'Biryani' },
    { id: 'starters', name: 'Starters' },
    { id: 'beverages', name: 'Beverages' },
    { id: 'desserts', name: 'Desserts' }
  ];

  const addToOrder = (item) => {
    const existingItem = orders.find(o => o.id === item.id);
    if (existingItem) {
      setOrders(orders.map(o => 
        o.id === item.id ? { ...o, quantity: o.quantity + 1 } : o
      ));
    } else {
      setOrders([...orders, { ...item, quantity: 1 }]);
    }
  };

  const removeFromOrder = (id) => {
    setOrders(orders.filter(o => o.id !== id));
  };

  const updateQuantity = (id, newQuantity) => {
    if (newQuantity < 1) {
      removeFromOrder(id);
    } else {
      setOrders(orders.map(o => 
        o.id === id ? { ...o, quantity: newQuantity } : o
      ));
    }
  };

  const calculateSubtotal = () => {
    return orders.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  };

  const calculateGST = () => {
    return calculateSubtotal() * 0.05;
  };

  const calculateTotal = () => {
    return calculateSubtotal() + calculateGST();
  };

  const generateBill = () => {
    if (orders.length === 0) {
      alert('Please add items to the order');
      return;
    }
    alert(`Bill generated successfully!\nCustomer: ${customerName || 'Guest'}\nTable: ${tableNumber || 'N/A'}\nTotal: ₹${calculateTotal().toFixed(2)}`);
  };

  const clearOrder = () => {
    setOrders([]);
    setCustomerName('');
    setTableNumber('');
  };

  const filteredMenu = selectedCategory === 'all' 
    ? menuItems 
    : menuItems.filter(item => item.category === selectedCategory);

  return (
    <div className="min-h-screen bg-gradient-to-br from-orange-50 to-red-50">
      {/* Header */}
      <div className="bg-gradient-to-r from-orange-600 to-red-600 text-white p-6 shadow-lg">
        <div className="max-w-7xl mx-auto flex items-center gap-3">
          <UtensilsCrossed className="w-10 h-10" />
          <div>
            <h1 className="text-3xl font-bold">தமிழ் உணவகம்</h1>
            <p className="text-orange-100">Tamil Restaurant Billing System</p>
          </div>
        </div>
      </div>

      <div className="max-w-7xl mx-auto p-6 grid grid-cols-1 lg:grid-cols-3 gap-6">
        {/* Menu Section */}
        <div className="lg:col-span-2">
          <div className="bg-white rounded-lg shadow-lg p-6">
            <h2 className="text-2xl font-bold text-gray-800 mb-4 border-b-2 border-orange-500 pb-2">Menu</h2>
            
            {/* Category Filter */}
            <div className="flex flex-wrap gap-2 mb-6">
              {categories.map(cat => (
                <button
                  key={cat.id}
                  onClick={() => setSelectedCategory(cat.id)}
                  className={`px-4 py-2 rounded-full text-sm font-medium transition ${
                    selectedCategory === cat.id
                      ? 'bg-orange-600 text-white'
                      : 'bg-gray-100 text-gray-700 hover:bg-gray-200'
                  }`}
                >
                  {cat.name}
                </button>
              ))}
            </div>

            {/* Menu Items Grid */}
            <div className="grid grid-cols-1 md:grid-cols-2 gap-4 max-h-96 overflow-y-auto">
              {filteredMenu.map(item => (
                <div
                  key={item.id}
                  className="border-2 border-gray-200 rounded-lg p-4 hover:border-orange-500 transition cursor-pointer"
                  onClick={() => addToOrder(item)}
                >
                  <div className="flex justify-between items-start">
                    <div className="flex-1">
                      <h3 className="font-semibold text-gray-800">{item.name}</h3>
                      <p className="text-orange-600 font-bold mt-1">₹{item.price}</p>
                    </div>
                    <Plus className="w-6 h-6 text-orange-600 flex-shrink-0" />
                  </div>
                </div>
              ))}
            </div>
          </div>
        </div>

        {/* Order Section */}
        <div className="lg:col-span-1">
          <div className="bg-white rounded-lg shadow-lg p-6 sticky top-6">
            <h2 className="text-2xl font-bold text-gray-800 mb-4 border-b-2 border-orange-500 pb-2">Current Order</h2>
            
            {/* Customer Details */}
            <div className="mb-4 space-y-3">
              <input
                type="text"
                placeholder="Customer Name"
                value={customerName}
                onChange={(e) => setCustomerName(e.target.value)}
                className="w-full px-3 py-2 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
              />
              <input
                type="text"
                placeholder="Table Number"
                value={tableNumber}
                onChange={(e) => setTableNumber(e.target.value)}
                className="w-full px-3 py-2 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
              />
            </div>

            {/* Order Items */}
            <div className="space-y-3 mb-4 max-h-64 overflow-y-auto">
              {orders.length === 0 ? (
                <p className="text-gray-500 text-center py-8">No items added</p>
              ) : (
                orders.map(item => (
                  <div key={item.id} className="flex items-center gap-2 bg-gray-50 p-3 rounded-lg">
                    <div className="flex-1">
                      <p className="font-medium text-gray-800">{item.name}</p>
                      <p className="text-sm text-gray-600">₹{item.price} × {item.quantity}</p>
                    </div>
                    <div className="flex items-center gap-2">
                      <button
                        onClick={() => updateQuantity(item.id, item.quantity - 1)}
                        className="w-7 h-7 bg-gray-200 rounded hover:bg-gray-300 font-bold"
                      >
                        -
                      </button>
                      <span className="w-8 text-center font-semibold">{item.quantity}</span>
                      <button
                        onClick={() => updateQuantity(item.id, item.quantity + 1)}
                        className="w-7 h-7 bg-gray-200 rounded hover:bg-gray-300 font-bold"
                      >
                        +
                      </button>
                      <button
                        onClick={() => removeFromOrder(item.id)}
                        className="ml-2 text-red-600 hover:text-red-800"
                      >
                        <Trash2 className="w-5 h-5" />
                      </button>
                    </div>
                  </div>
                ))
              )}
            </div>

            {/* Bill Summary */}
            {orders.length > 0 && (
              <div className="border-t-2 border-gray-200 pt-4 space-y-2">
                <div className="flex justify-between text-gray-700">
                  <span>Subtotal:</span>
                  <span>₹{calculateSubtotal().toFixed(2)}</span>
                </div>
                <div className="flex justify-between text-gray-700">
                  <span>GST (5%):</span>
                  <span>₹{calculateGST().toFixed(2)}</span>
                </div>
                <div className="flex justify-between text-xl font-bold text-gray-900 pt-2 border-t-2 border-gray-200">
                  <span>Total:</span>
                  <span className="text-orange-600">₹{calculateTotal().toFixed(2)}</span>
                </div>
              </div>
            )}

            {/* Action Buttons */}
            <div className="mt-6 space-y-2">
              <button
                onClick={generateBill}
                className="w-full bg-gradient-to-r from-orange-600 to-red-600 text-white py-3 rounded-lg font-semibold hover:from-orange-700 hover:to-red-700 transition flex items-center justify-center gap-2"
              >
                <Receipt className="w-5 h-5" />
                Generate Bill
              </button>
              <button
                onClick={clearOrder}
                className="w-full bg-gray-200 text-gray-700 py-3 rounded-lg font-semibold hover:bg-gray-300 transition"
              >
                Clear Order
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

