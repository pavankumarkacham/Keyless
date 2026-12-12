# 
import React, { useState } from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
  SafeAreaView,
  StatusBar,
  ScrollView
} from 'react-native';

export default function App() {
  const [unlocked, setUnlocked] = useState(false);

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="light-content" />

      <ScrollView contentContainerStyle={styles.content}>

        <Text style={styles.logo}>KEYLESS</Text>
        <Text style={styles.tagline}>
          Your identity. Your security.
        </Text>

        <View style={styles.iconBox}>
          <Text style={styles.lock}>🔐</Text>
        </View>

        {!unlocked ? (
          <>
            <Text style={styles.heading}>
              Welcome to KEYLESS
            </Text>

            <Text style={styles.description}>
              One identity. Multiple accounts.
              A simpler digital life.
            </Text>

            <View style={styles.card}>
              <Text style={styles.cardTitle}>
                Your digital identity
              </Text>
              <Text style={styles.cardDescription}>
                Your secure identity journey starts here.
              </Text>
            </View>

            <TouchableOpacity
              style={styles.button}
              onPress={() => setUnlocked(true)}
            >
              <Text style={styles.buttonText}>
                EXPLORE KEYLESS
              </Text>
            </TouchableOpacity>

            <Text style={styles.note}>
              Prototype demonstration.
              Biometric authentication is coming next.
            </Text>
          </>
        ) : (
          <>
            <Text style={styles.heading}>
              Your Identity Dashboard
            </Text>

            <Text style={styles.success}>
              Welcome to your KEYLESS demo!
            </Text>

            <View style={styles.card}>
              <Text style={styles.cardTitle}>
                Identity status
              </Text>
              <Text style={styles.cardDescription}>
                Prototype active
              </Text>
            </View>

            <View style={styles.card}>
              <Text style={styles.cardTitle}>
                Security
              </Text>
              <Text style={styles.cardDescription}>
                Biometric integration pending
              </Text>
            </View>

            <View style={styles.card}>
              <Text style={styles.cardTitle}>
                Connected accounts
              </Text>
              <Text style={styles.cardDescription}>
                No accounts connected yet
              </Text>
            </View>

            <TouchableOpacity
              style={styles.button}
              onPress={() => setUnlocked(false)}
            >
              <Text style={styles.buttonText}>
                LOCK KEYLESS DEMO
              </Text>
            </TouchableOpacity>
          </>
        )}

        <Text style={styles.footer}>
          KEYLESS © 2026
        </Text>

      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#0B1428',
  },
  content: {
    flexGrow: 1,
    padding: 28,
    justifyContent: 'center',
    alignItems: 'center',
  },
  logo: {
    color: '#FFFFFF',
    fontSize: 34,
    fontWeight: 'bold',
    letterSpacing: 5,
    marginTop: 35,
  },
  tagline: {
    color: '#9CAAC2',
    fontSize: 14,
    marginTop: 8,
    marginBottom: 35,
  },
  iconBox: {
    width: 115,
    height: 115,
    borderRadius: 30,
    backgroundColor: '#172A49',
    justifyContent: 'center',
    alignItems: 'center',
    marginBottom: 28,
  },
  lock: {
    fontSize: 55,
  },
  heading: {
    color: '#FFFFFF',
    fontSize: 25,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 12,
  },
  description: {
    color: '#AAB8CC',
    fontSize: 15,
    textAlign: 'center',
    lineHeight: 24,
    marginBottom: 28,
  },
  card: {
    backgroundColor: '#17253D',
    width: '100%',
    padding: 20,
    borderRadius: 16,
    marginBottom: 14,
    borderWidth: 1,
    borderColor: '#293C5C',
  },
  cardTitle: {
    color: '#FFFFFF',
    fontSize: 17,
    fontWeight: 'bold',
  },
  cardDescription: {
    color: '#AAB8CC',
    fontSize: 13,
    marginTop: 8,
  },
  button: {
    backgroundColor: '#3978F6',
    width: '100%',
    padding: 19,
    borderRadius: 14,
    alignItems: 'center',
    marginTop: 22,
  },
  buttonText: {
    color: '#FFFFFF',
    fontSize: 14,
    fontWeight: 'bold',
    letterSpacing: 1,
  },
  note: {
    color: '#7789A5',
    fontSize: 11,
    textAlign: 'center',
    marginTop: 18,
    lineHeight: 18,
  },
  success: {
    color: '#55D6A0',
    fontSize: 15,
    marginBottom: 25,
  },
  footer: {
    color: '#687A95',
    fontSize: 11,
    marginTop: 40,
    marginBottom: 20,
  },
});
