FROM debian:trixie

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
		meson \
		ninja-build \
		cmake \
		pkg-config \
		git \
		ca-certificates \
    	libudev-dev \
		libssl-dev \
		i2c-tools \
		gnutls-bin \
    && rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/MicrochipTech/cryptoauthlib.git \
	&& cd cryptoauthlib \
	#&& sed -i 's/pTemplate->pValue, pTemplate->pValue/pTemplate->pValue, pTemplate->ulValueLen/' ./lib/pkcs11/pkcs11_debug.c \
	&& cmake . \
		-DATCA_OPENSSL=ON \
		-DATCA_HAL_I2C=ON \
		-DATCA_PKCS11=ON \
		-DATCA_PRINTF=OFF \
		-DATCA_HAL_KIT_HID=OFF \
		-DBUILD_TESTS=OFF \
		-DPKCS11_DEBUG_ENABLE=OFF \
		-DCMAKE_INSTALL_PREFIX=/usr \
		-DCMAKE_INSTALL_SYSCONFDIR=/etc \
		-DCMAKE_INSTALL_LOCALSTATEDIR=/var \
		-DCMAKE_C_FLAGS="-Wno-error=incompatible-pointer-types" \
	&& make \
	&& make install \
	&& cd ..

COPY 0.conf /var/lib/cryptoauthlib/
COPY cryptoauthlib.conf /etc/cryptoauthlib/cryptoauthlib.conf


RUN git clone https://github.com/latchset/pkcs11-provider.git \
	&& cd pkcs11-provider \
	&& meson setup builddir \
	&& meson compile -C builddir \
	&& meson install -C builddir

COPY openssl.cnf /etc/ssl/
RUN chmod 644 /etc/ssl/openssl.cnf


CMD ["/bin/bash"]
