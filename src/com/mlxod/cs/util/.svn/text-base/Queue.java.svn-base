package com.mlxod.cs.util;

public class Queue<T> {

	static class Node<T> {

		private Node<T> next;
		private T value;

		public Node(T value) {
			this.value = value;
		}

		public T getValue() {
			return value;
		}

		public Node<T> next() {
			return next;
		}

		public void setNext(Node<T> next) {
			this.next = next;
		}

		public void setValue(T value) {
			this.value = value;
		}
	}

	private Node<T> root;

	public Queue(T value) {
		root = new Node<T>(value);
	}

	public Node<T> deque() {

		Node<T> node = root;
		Node<T> previous = null;

		while (node.next() != null) {
			previous = node;
			node = node.next();
		}
		node = previous.next();
		previous.setNext(null);
		return node;
	}

	public void enque(T value) {
		Node<T> node = new Node<T>(value);
		node.setNext(root);
		root = node;
	}
}