install:
	git clone --depth=1 -b v29.2.0 https://gitlab.com/bitcoin-cash-node/bitcoin-cash-node src && \
	mkdir -p src/build && \
	cd src/build && \
	cmake -GNinja -DCLIENT_VERSION_IS_RELEASE=ON -DENABLE_UPNP=OFF -DBUILD_BITCOIN_WALLET=OFF -DBUILD_BITCOIN_ZMQ=OFF -DBUILD_BITCOIN_QT=OFF .. && \
	ninja && \
	ninja install
